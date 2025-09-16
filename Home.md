buildscript {
    ext {
        springBootVersion = '3.4.5'
        usaaKafkaAutoconfigurationVersion = '3.3.0'
        usaaConjurCredentialsVersion = '1.3.2'
        avroSerializerVersion = '7.9.0'
        bkSpringKafkaAutoconfigureVersion = '3.0.2'
        buildInfoExtractorGradleVersion = '4.33.1'
    }

    dependencies {
        // Support for legacy plugin application
        classpath "com.usaa.grp-pi-gradle:build-defaults-plugin:2.5.0"
        classpath "org.jfrog.buildinfo:build-info-extractor-gradle:${buildInfoExtractorGradleVersion}"
        classpath "org.sonarsource.scanner.gradle:sonarqube-gradle-plugin:2.8"
        classpath "com.usaa.grp-pi-gradle:sonarqube-quality-gates-plugin:2.4.0"
    }
}

plugins {
    id "java"
    id "java-library"
    id "jacoco"
    id "maven-publish"
    id "idea"
    id "org.springframework.boot" version "${springBootVersion}"
    id "com.jfrog.artifactory" version '5.2.5'
    id "com.github.ben-manes.versions" version '0.51.0'
    id "io.spring.dependency-management" version '1.1.7'
    id "com.diffplug.spotless" version '7.0.3'
    id "io.freefair.lombok" version '8.13.1'
    id "com.github.davidmc24.gradle.plugin.avro" version '1.9.1'
    id "com.github.node-gradle.node" version "7.1.0"
    id "com.gorylenko.gradle-git-properties" version "2.5.2"
}

// Legacy plugin application for USAA plugins
apply plugin: "build-defaults"

apply plugin: 'org.sonarqube'
apply plugin: 'sonarqube-quality-gates'

// Configure Java 21 for compilation and runtime
java {
    toolchain {
        languageVersion = JavaLanguageVersion.of(21)
    }
}

// Ensure all compile tasks use Java 21
tasks.withType(JavaCompile) {
    options.release = 21
}

gitProperties {
    dateFormat = "yyyy-MM-dd'T'HH:mmZ"
    dateFormatTimeZone = "CST"
}

springBoot {
    buildInfo()
}



node {
   download = false
}


tasks.register('installNewman', NpmTask) {
    args = ['install', 'newman@6.2.1', '--strict-ssl=false', '--save-dev']
}

tasks.register('postman', NpxTask) {
    dependsOn installNewman
    command = 'newman'
    def environmentFile = System.getenv("POSTMAN_ENVIRONMENT_FILE") ?: "src/integrationTest/postman/bk-cl-loan-activity-kafka-consumer_dev.postman_environment.json"
    args = [
            'run', '--disable-unicode',
            '--environment', environmentFile,
            'src/integrationTest/postman/bk-cl-loan-activity-kafka-consumer.postman_collection.json',
            '-k', '-r', 'cli,junit,json',
            '--reporter-junit-export', './build/test-results/postman/newman_junit.xml',
            '--reporter-json-export', './build/test-results/postman/newman_json.json'
    ]
}

jar {
    // We don"t need the "plain" jar; we only need the "boot" jar. That would create two different jars,
    // and that also messes with our startup scripts.
    enabled = false
}

configurations.all {
        resolutionStrategy {
            eachDependency { DependencyResolveDetails details ->
                if (details.requested.group == 'org.apache.commons'
                        && details.requested.name == 'commons-compress') {
                    details.useVersion '1.27.1'
                    details.because 'Fix for vulnurability CVE-2024-25710'
                }
                if (details.requested.group == 'org.apache.avro'
                        && details.requested.name == 'avro') {
                    details.useVersion '1.12.0'
                    details.because 'Fix for vulnerability CVE-2024-47561'
                }
                if (details.requested.group == 'commons-beanutils'
                        && details.requested.name == 'commons-beanutils') {
                    details.useVersion '1.11.0'
                    details.because 'Fix for vulnerability CVE-2025-48734'
                }
                if (details.requested.group == 'commons-lang3'
                        && details.requested.name == 'commons-lang3') {
                    details.useVersion '3.18.0'
                    details.because 'Fix for vulnerability CVE-2025-48924'
                }
            }
        }
    }

repositories {
    ['usaa-mvn',
     'usaa-mvn-internal',
     'mvn-remote-central',
     'usaa-mvn-internal-managed',
     'usaa-mvn-internal-managed-snapshots',
     'usaa-mvn-tp-vendor',
     'confluent-mvn',
     'confluent-mvn-cache'].each { repo ->
        maven {
            credentials {
                username = "${maven_user}"
                password = "${maven_pass}"
            }
            url "https://repo.usaa.com/artifactory/$repo"
        }
    }
    maven { url "https://repo.usaa.com/artifactory/usaa-mvn-internal" }
}

dependencies {
    // Spring Dependencies
    implementation 'org.springframework.boot:spring-boot-starter-validation'
    implementation 'org.springframework.boot:spring-boot-starter-web'
    implementation 'org.springframework.boot:spring-boot-starter-webflux'
    implementation "org.springframework.boot:spring-boot-starter-actuator"
    implementation "org.springframework.kafka:spring-kafka"
    annotationProcessor "org.springframework.boot:spring-boot-configuration-processor"


    // USAA Dependencies
    implementation 'com.usaa.grp-usaa-spring-shared:usaa-spring-boot-rest-client-starter:6.2.3'
    implementation "com.usaa.grp-usaa-spring-shared:usaa-credentials-spring-boot-starter-conjur:${usaaConjurCredentialsVersion}"
    implementation "com.usaa.grp-pi-kafka-spring-boot-starter:usaa-kafka-spring-boot-starter:${usaaKafkaAutoconfigurationVersion}"
    implementation "com.usaa.grp-bk-card-platform:bk-spring-kafka-autoconfigure:${bkSpringKafkaAutoconfigureVersion}"

    // Logback Dependencies
    implementation 'net.logstash.logback:logstash-logback-encoder:8.0'
    implementation 'ch.qos.logback:logback-access:1.4.11'

    // Apache Avro Dependencies
    implementation "io.confluent:kafka-avro-serializer:${avroSerializerVersion}"

    // Metrics Dependencies
    implementation "io.micrometer:micrometer-registry-prometheus"


    // Testing Dependencies
    testImplementation "org.springframework.kafka:spring-kafka-test"
    testImplementation "org.springframework.boot:spring-boot-starter-test"
    testImplementation "org.rocksdb:rocksdbjni:10.1.3"
    testImplementation "io.github.hakky54:logcaptor:2.9.2"
    testImplementation "com.squareup.okhttp3:mockwebserver:4.12.0"
    testImplementation "io.projectreactor:reactor-test:3.6.11"

}

ext['netty.version'] = '4.1.118.Final'
ext['tomcat.version'] = '10.1.41'

publishing {
    publications {
        bootJava(MavenPublication) {
            from components.java
            artifact bootJar
            versionMapping {
                usage("java-api") {
                    fromResolutionOf("runtimeClasspath")
                }
                usage("java-runtime") {
                    fromResolutionResult()
                }
            }
        }
    }
}

artifactory {
    contextUrl = 'https://repo.usaa.com/artifactory'

    publish {
        repository {
            repoKey = version.endsWith("SNAPSHOT") ? "usaa-mvn-internal-managed-snapshots" : "usaa-mvn-internal-managed"
            username = "${maven_user}"
            password = "${maven_pass}"
        }
        defaults {
            properties = ['artifactory.licenses': 'USAA-Internal']

            publications('bootJava')
        }
    }
}

// Customize configuration to support integration tests and Spring Boot devtools
configurations {
    integrationTestImplementation.extendsFrom testImplementation
    integrationTestRuntimeOnly.extendsFrom testRuntimeOnly
    integrationTestCompile.extendsFrom testCompile
    integrationTestCompileOnly.extendsFrom testCompileOnly
    integrationTestAnnotationProcessor.extendsFrom testAnnotationProcessor

    developmentOnly
    runtimeClasspath {
        extendsFrom developmentOnly
    }
}

sourceSets {
    integrationTest {
        compileClasspath += sourceSets.main.output
        compileClasspath += sourceSets.test.output

        runtimeClasspath += sourceSets.main.output
        runtimeClasspath += sourceSets.test.output
    }
}

test {
    useJUnitPlatform()
    testLogging {
        events = ["FAILED", "SKIPPED"]
        exceptionFormat = "full"
    }
    reports {
        junitXml.required = true
        html.required = true
    }
}

task integrationTest(type: Test) {
    useJUnitPlatform()
    group = "verification"
    description = 'Integration Testing'
    testClassesDirs = sourceSets.integrationTest.output.classesDirs
    classpath = sourceSets.integrationTest.runtimeClasspath
    shouldRunAfter test
    reports {
        junitXml.required = true
        html.required = true
    }
}


// ***** force IntelliJ mark integrationTest directory as test source ***** //
idea {
    module {
        testSourceDirs += [
                file('src/integrationTest/java')
        ]
    }
}

def packagesToExclude = [
        '**/com/usaa/bk/cl/member/notifications/configuration/**',
        '**/com/usaa/bk/cl/member/notifications/models/**',
        '**/com/usaa/bk/cl/member/notifications/controllers/**',
        '**/com/usaa/bk/cl/member/notifications/BkClLoanActivityKafkaConsumer.**',
        '**/com/usaa/bank/lending/avro/**'
]


// ***** minimum value should be adjusted to whatever your standards require ***** //
jacocoTestCoverageVerification {
    afterEvaluate {
        getClassDirectories().setFrom(classDirectories.files.collect {
            fileTree(dir: it, exclude: packagesToExclude)
        })
    }

    violationRules {
        rule {
            limit {
                minimum = 0.80
            }
        }
    }
}

// ***** Provides example of how various packages may be omitted from the report ***** //
jacocoTestReport {
    dependsOn test
    reports {
        xml.required.set(true)
        csv.required.set(true)
        html.required.set(true)
        html.outputLocation.set(layout.buildDirectory.dir("reports/jacoco/test/html"))
    }
    afterEvaluate {
        classDirectories.setFrom(files(classDirectories.files.collect {
            fileTree(dir: it, exclude: packagesToExclude)
        }))
    }
}

compileJava.dependsOn(processResources)
check.dependsOn jacocoTestCoverageVerification
test.finalizedBy(project.tasks.jacocoTestReport)

project.tasks["sonarqube"].dependsOn test
sonarqube {
    properties {
        property "sonar.coverage.jacoco.xmlReportPaths", "${layout.buildDirectory.get()}/reports/jacoco/test/jacocoTestReport.xml"
        property "sonar.exclusions", String.join(",", packagesToExclude)
    }
}

test.doLast {
    println "\nCodeCoverageReport : file://${layout.buildDirectory.get()}/reports/jacoco/test/html/index.html"
}

// snippets
/*

 ./gradlew htmlDependencyReport  --> To generate HTML with all jars dependency.
 ./gradlew buildEnvironment  --> For Gradle Env dependency . Not for Projects
 ./gradlew dependencyInsight --dependency <<spring-beans>>   --> To identify one library dependency graph. For eg spring-beans
 ./gradlew dependencyUpdates   --> To list latest dependency jars
 ./gradlew test jacocoTestReport
 ./gradlew sonarqube -Dsonar.host.url=https://prodsonar.usaa.com -Dsonar.login=     --> Run from local using below command updates codecoverage in prodsonar

*/

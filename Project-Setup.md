# Project setup

The quickest way to set up a project using Phantom Loader is to use the official [template project](https://github.com/PhantomLoader/TemplateProject).

If you decide to use the template, you may skip directly to the [Compiler options](#compiler-options) section, otherwise the next two sections will help you set up a project manually.

## Project structure

Generally, the gradle project should have three modules: a common module, a Fabric module, and a Forge module, although the Fabric and the Forge module are going to be mostly empty or completely empty and are only going to store a `build.gradle` file.

The `settings.gradle` file of the root project should specify the repositories where to find the gradle plugins required by Fabric and Forge:

```groovy
pluginManagement {
    repositories {
        gradlePluginPortal()
        maven {
            name = 'Forge'
            url = 'https://maven.minecraftforge.net/'
        }
        maven {
            name = 'Fabric'
            url = 'https://maven.fabricmc.net/'
        }
        maven {
            name = 'Sponge Snapshots'
            url = 'https://repo.spongepowered.org/repository/maven-public/'
        }
    }
}

rootProject.name = 'Project name goes here'

include 'common', 'forge', 'fabric'
```

The `build.gradle` file of the root project should define tasks common to all subprojects, such as the group id, your mod's version, maven repositories, and the jar manifest attributes.

```groovy
subprojects {
    apply plugin: 'java'
    apply plugin: 'maven-publish'

    // Group id and mod version
    group = 'your.group.here'
    version = '1.0'

    // Mojang ships Java 17 to end users in 1.18+
    java.toolchain.languageVersion = JavaLanguageVersion.of(17)

    // Phantom loader artifacts are stored in the Maven central repository
    repositories {
        mavenCentral()
        maven {
            name = 'CurseMaven'
            url = 'https://cursemaven.com'
        }
    }

    // Jar manifest attributes
    jar {
        manifest {
            attributes([
                    "Specification-Title": rootProject.name,
                    "Specification-Vendor": 'Your-name-here',
                    "Specification-Version": project.version,
                    "Implementation-Title": project.name,
                    "Implementation-Version": project.jar.archiveVersion,
                    "Implementation-Vendor": 'Your-name-here',
                    "Implementation-Timestamp": new Date().format("yyyy-MM-dd'T'HH:mm:ssZ")
            ])
        }
    }
}
```

Note that you may want to include some properties, such as the mod's version and the mod's group id, in a `gradle.properties` file.

The next section will explain how to configure the individual subprojects.

## Project dependencies

The common module should depend on the vanilla Minecraft code and the common artifact of Phantom Library.
It should not depend on any specific mod loader.

```groovy
plugins {
    // Minecraft dependency
    id 'org.spongepowered.gradle.vanilla' version '0.2.1-SNAPSHOT'
}

minecraft {
    // Change this to the desired Minecraft version
    version '1.20.1'
}

dependencies {
    // Mixin dependency
    compileOnly 'org.spongepowered:mixin:0.8.5'
    // Phantom library dependency
    implementation "io.github.phantomloader:library-common:20.1.1"
    // Or "io.github.phantomloader:library-common:${phantomVersion}" if you've define phantomVersion in gradle.properties
}
```

The other two subprojects should be dependent on the common module as well as the respective mod loader and the loader-specific artifact of the Phantom Library.
They should also depend on the Phantom annotation processor with the `annotationProcessor` configuration, which will generate the loader-specific code when you run `./gradlew build`.
Their `build.gradle` file might look very similar to the one you would use for a mod created for a single mod loader and can define loader-specific tasks, such as the generation of run configurations.

The `build.gradle` file in the Forge module should look like this:

```groovy
plugins {
    // Idea plugin
    id 'idea'
    // Forge gradle plugin
    id 'net.minecraftforge.gradle' version '[6.0,6.2)'
}

base {
    // Archive name for the forge mod
    archivesName = "${modId}-forge"
}

minecraft {
    // Minecraft version
    mappings channel: 'official', version: minecraftVersion
    // Forge run configurations
    runs {
        client {
            workingDirectory project.file('../.minecraft')
            ideaModule "${rootProject.name}.${project.name}.main"
            mods {
                "${modId}" {
                    source sourceSets.main
                }
            }
        }
    }
}

dependencies {
    // Minecraft forge dependency
    minecraft "net.minecraftforge:forge:${minecraftVersion}-${forgeVersion}"
    // Common module dependency
    implementation project(':common')
    // Phantom library dependency (replace this with the correct version)
    implementation fg.deobf("curse.maven:phantom-loader-958545:5015763")
    // The annotation processor will generate loader-specific code when you run ./gradlew build
    annotationProcessor fg.deobf("io.github.phantomloader:library-forge:${phantomVersion}")
    annotationProcessor "io.github.phantomloader:processor-forge:${phantomVersion}"
}

tasks.withType(JavaCompile).configureEach {
    // Copy sources from the common module
    source project(':common').sourceSets.main.allSource
    // See the next section for compiler options
    //options.compilerArgs.add "-AforgeVersion=${forgeVersion}"
    //...
}

processResources {
    // Copy resources from the common module
    from project(':common').sourceSets.main.resources
}

jar {
    // Re-obfuscate the jar
    finalizedBy 'reobfJar'
}
```

The `build.gradle` file of the Fabric module should look like this:

```groovy
plugins {
    // Idea plugin
    id 'idea'
    // Fabric plugin
    id 'fabric-loom' version '1.2-SNAPSHOT'
}

base {
    // Archive name for the fabric mod
    archivesName = "${modId}-fabric"
}

loom {
    // Fabric run configurations
    runs {
        client {
            client()
            ideConfigGenerated(true)
            runDir('../.minecraft')
        }
    }
    // Add the common module to the classpath to allow fabric to find resources
    mods {
        "${modId}" {
            sourceSet sourceSets.main
            sourceSet project(':common').sourceSets.main
        }
    }
}

dependencies {
    // Minecraft dependency
    minecraft "com.mojang:minecraft:${minecraftVersion}"
    mappings loom.officialMojangMappings()
    // Fabric loader and api dependency
    modImplementation "net.fabricmc:fabric-loader:${fabricVersion}"
    modImplementation "net.fabricmc.fabric-api:fabric-api:${fabricApiVersion}+${minecraftVersion}"
    // Common module dependency
    implementation project(':common')
    // Phantom library dependency (replace this with the correct version)
    modImplementation "curse.maven:phantom-loader-958545:5015762"
    // The annotation processor will generate loader-specific code when you run ./gradlew build
    annotationProcessor "io.github.phantomloader:library-fabric:${phantomVersion}"
    annotationProcessor "net.fabricmc:fabric-loader:${fabricVersion}"
    annotationProcessor "io.github.phantomloader:processor-fabric:${phantomVersion}"
}

tasks.withType(JavaCompile).configureEach {
    // Copy sources from the common module
    source project(':common').sourceSets.main.allSource
    // See the next section for compiler options
    //options.compilerArgs.add "-AforgeVersion=${forgeVersion}"
    //...
}

processResources {
    // Copy resources from the common module
    from project(':common').sourceSets.main.resources
}
```

## Compiler options

The Phantom annotation processor will generate loader-specific code and mod files when you run `./gradlew build`.
To do that, it requires some options to be passed to the compiler.

Compiler options can be added in gradle by adding `options.compilerArgs.add "-AoptionName=value"` inside the `JavaCompile` task.
It is a good idea to store these options in the `gradle.properties` file and add them with `options.compilerArgs.add "-AoptionName=${optionName}"`, since most of them are needed both in the Fabric and in the Forge module.

Example:
```groovy
tasks.withType(JavaCompile).configureEach {
    options.compilerArgs.add "-AmodId=${modId}"
    options.compilerArgs.add "-AmodName=${modName}"
    ...
}
```

Below is a list of all options used by the Phantom annotation processor:

* `minecraftVersion`: The version of Minecraft that your mod was made for. (required)
* `phantomVersion`: The version of the Phantom Library that your mod depends on. (required)
* `forgeVersion`: The version of the Forge loader that your mod uses. (required for Forge)
* `fabricVersion`: The version of the Fabric loader that your mod uses. (required for Fabric)
* `fabricApiVersion`: The version of the Fabric API that your mod depends on. (required for Fabric)
* `modId`: The id of your mod. Used both by Forge and Fabric to identify mods. (required)
* `modVersion`: The version of your mod. (required)
* `modName`: The display name of your mod. (optional, defaults to "Unnamed")
* `modLicense`: Your mod's license. (optional, defaults to "All rights reserved")
* `modGroupId`: The group id of your project. This should match the base package used for the mod sources and follow the package naming conventions. The Phantom annotation processor will use this to generate the classes at the right location. (required)
* `modAuthors`: A comma-separated list of authors. (optional)
* `modDescription`: A long description of your mod. Used in Forge's `mods.toml` file. (optional)
* `modCredits`: Additional credits for your mod can go here. Used in Forge's `mods.toml` file. (optional)
* `modSource`: URL that points to your mod's repository. Used in Fabric's `fabric.mod.json` file. (optional)
* `modUrl`: URL that points to your mod's homepage. Used both in Forge's `mods.toml` file and Fabric's `fabric.mod.json`. (optional, will use the same URL as `modSource` if left blank)
* `modIssues`: URL that points to your mod's issue tracker. Used in Forge's `mods.toml` file. (optional, will use the same URL as `modSource` if left blank)
* `modLogo`: A path to an image file in your resources folder to be used as Forge's mod logo. (optional, defaults to "logo.png")
* `modIcon`: A path to an image file in your resources folder to be used as Fabric's mod icon. (optional, defaults to "icon.png")
* `modMixin`: A path to a mixin file needed to make mixins work in Fabric. (optional)
* `fabricMixin`: A path to a mixin file for fabric-specific mixins. (optional)

## Next section

Now that your project is set up correctly, you should be able to use Forge and Fabric's gradle plugin as you would do in a normal multi-module mod project. Run `./gradlew build genIntellijRuns` to generate run configurations for Forge and refresh the project to generate run configurations for Fabric.

Take a look at [Basic concepts](https://github.com/PhantomLoader/PhantomLoader/wiki/basic-concepts) to get started with development!

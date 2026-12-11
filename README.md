[![Published on Vaadin Directory](https://img.shields.io/badge/Vaadin%20Directory-published-00b4f0.svg)](https://vaadin.com/directory/component/chipfield-addon)
[![Stars on vaadin.com/directory](https://img.shields.io/vaadin-directory/star/chipfield-addon.svg)](https://vaadin.com/directory/component/chipfield-addon)
[![Build Status](https://github.com/FlowingCode/ChipFieldAddon/actions/workflows/maven.yml/badge.svg)](https://github.com/FlowingCode/ChipFieldAddon/actions/workflows/maven.yml)
[![Vaadin Directory](https://img.shields.io/vaadin-directory/v/chipfield-addon)](https://vaadin.com/directory/component/chipfield-addon)
[![Javadoc](https://img.shields.io/badge/javadoc-00b4f0)](https://javadoc.flowingcode.com/artifact/com.flowingcode.vaadin.addons.chipfield/chipfield-addon)

# Chip Field Add-on

Vaadin Flow integration of https://github.com/ThomasCybulski/paper-chip, based on https://github.com/bastiion/paper-chip for Polymer 3 support

## Features

* Select multiple values, displayed as chips, with autocomplete from a list of items or a data provider
* Optionally create new items from the typed text, with a new item handler
* Closable chips
* Listeners for chips created, removed and clicked
* Restrict the typed characters with an allowed pattern, and validate the input with a validation pattern
* Binder support
* Read-only, disabled and required states
* Option to hide the floating label
* Styling with themes

## Supported versions

Supported versions: Vaadin 14-25 (add-on version 2.x)

## Online demo

[Online demo here](https://addonsv25.flowingcode.com/chipfield)

## Download release

[Available in Vaadin Directory](https://vaadin.com/directory/component/chipfield-addon)

### Maven install

Add the following dependencies in your pom.xml file:

```xml
<dependency>
   <groupId>com.flowingcode.vaadin.addons.chipfield</groupId>
   <artifactId>chipfield-addon</artifactId>
   <version>X.Y.Z</version>
</dependency>
```
<!-- the above dependency should be updated with latest released version information -->

```xml
<repository>
   <id>vaadin-addons</id>
   <url>https://maven.vaadin.com/vaadin-addons</url>
</repository>
```

SNAPSHOT versions are published to [GitHub Packages](https://github.com/FlowingCode/ChipFieldAddon/packages) (`https://maven.pkg.github.com/FlowingCode/ChipFieldAddon`), which requires authenticating with a GitHub token that has the `read:packages` scope.

## Building and running demo

- git clone repository
- mvn clean install jetty:run

To see the demo, navigate to http://localhost:8080/

## Release notes

See [here](https://github.com/FlowingCode/ChipFieldAddon/releases)

## Issue tracking

The issues for this add-on are tracked on its github.com page. All bug reports and feature requests are appreciated. 

## Contributions

Contributions are welcome. There are two primary ways you can contribute: by reporting issues or by submitting code changes through pull requests. To ensure a smooth and effective process for everyone, please follow the guidelines below for the type of contribution you are making.

#### 1. Reporting Bugs and Requesting Features

Creating an issue is a highly valuable contribution. If you've found a bug or have an idea for a new feature, this is the place to start.

* Before creating an issue, please check the existing issues to see if your topic is already being discussed.
* If not, create a new issue, choosing the right option: "Bug Report" or "Feature Request". Try to keep the scope minimal but as detailed as possible.

> **A Note on Bug Reports**
> 
> Please complete all the requested fields to the best of your ability. Each piece of information, like the environment versions and a clear description, helps us understand the context of the issue.
> 
> While all details are important, the **[minimal, reproducible example](https://stackoverflow.com/help/minimal-reproducible-example)** is the most critical part of your report. It's essential because it removes ambiguity and allows our team to observe the problem firsthand, exactly as you are experiencing it.

#### 2. Contributing Code via Pull Requests

As a first step, please refer to our [Development Conventions](https://github.com/FlowingCode/DevelopmentConventions) page to find information about Conventional Commits & Code Style requirements.

Then, follow these steps for creating a contribution:
 
- Fork this project.
- Create an issue to this project about the contribution (bug or feature) if there is no such issue about it already. Try to keep the scope minimal.
- Develop and test the fix or functionality carefully. Only include minimum amount of code needed to fix the issue.
- For commit message, use [Conventional Commits](https://github.com/FlowingCode/DevelopmentConventions/blob/main/conventional-commits.md) to describe your change.
- Send a pull request for the original project.
- Comment on the original issue that you have implemented a fix for it.

## License & Author

This add-on is distributed under Apache License 2.0. For license terms, see LICENSE.txt.

Chip Field Add-on is written by Flowing Code S.A.

# Developer Guide

## Getting started

Here is a simple example on how to try out the add-on component:

```java
List<Planet> availablePlanets = new ArrayList<>(Arrays.asList(new Planet("Mercury"), new Planet("Venus"), new Planet("Earth")));
ListDataProvider<Planet> ldp = new ListDataProvider<>(availablePlanets);

ChipField<Planet> chf = new ChipField<>("Choose planets", planet -> planet.getName());
chf.setDataProvider(ldp);
chf.setClosable(true);
chf.setNewItemHandler(label -> new Planet(label));
```

For more examples, see the [demo sources](https://github.com/FlowingCode/ChipFieldAddon/tree/master/src/test/java/com/flowingcode/vaadin/addons/chipfield).

### Easy API

```java
ChipField<String> chf = new ChipField<>("Select some planets", "Mercury", "Venus", "Earth", "Mars", "Jupiter", "Saturn", "Uranus", "Neptune");
Button b = new Button("Obtain selected planets");
b.addClickListener(event -> Notification.show("Planets: " + chf.getValue().stream().collect(Collectors.joining(","))));
```

### Binder support

```java
ChipField<String> chf = new ChipField<>("Choose planet features");
chf.setItems(Arrays.asList("Rings", "Moons", "Water", "Rocks", "Lava", "Ice", "Cold", "Heat", "Atmosphere"));
Binder<Planet> binder = new Binder<>();
binder.bind(chf, Planet::getFeatures, Planet::setFeatures);
binder.setBean(planet);
```

## Special configuration when using Spring

By default, Vaadin Flow only includes `com/vaadin/flow/component` to be always scanned for UI components and views. For this reason, the add-on might need to be allowed in order to display correctly. 

To do so, just add `com.flowingcode` to the `vaadin.allowed-packages` property (Vaadin 14-24.3: `vaadin.whitelisted-packages`) in `src/main/resources/application.properties`, like:

```
vaadin.allowed-packages = com.vaadin,org.vaadin,dev.hilla,com.flowingcode
```

More information on Spring scanning configuration [here](https://vaadin.com/docs/latest/integrations/spring/configuration/#configure-the-scanning-of-packages).


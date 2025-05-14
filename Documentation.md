# Description

`stomui` is a flexible component-based inventory framework for [Minestom](https://minestom.net).

# Requirements

- Minestom: `1.21.4` 
  - _Snapshot-Version `ebaa2bbf64`_
- JDK: `21`

# Dependencies

`stomui` has only one dependency.

- `adventure-minimessage` 
  - Version: `4.18.0`

# Documentation

- [Installation](#installtion)
- [Getting started](#getting-started)
- [Create your first `ViewComponent`](#create-your-first-viewcomponent)
- [Open your `ViewComponent`](#open-your-viewcomponent)

## Installation

### Repository

This library is hosted on maven central.

**Note:** You can find the [latest version here](https://mvnrepository.com/artifact/eu.koboo/stomui).

### Maven

_Adding dependency in Maven:_

````xml
<dependency>
    <groupId>eu.koboo</groupId>
    <artifactId>stomui</artifactId>
    <version>${version}</version>
</dependency>
````

### Gradle

_Adding dependency in Gradle (Groovy):_

````groovy
implementation "eu.koboo:stomui:${version}"
````

## Getting started

To use `stomui` you have to create a `ViewRegistry` using the following calls:

```java
// Creates a new ViewRegistry instance to use
ViewRegistry viewRegistry = MinestomUI.create();

// Registers the listeners of stomui on the Minestom Server
viewRegistry.enable();


// You could also disable the created ViewRegistry (e.g. on shutdown to cleanup safely)
viewRegistry.disable();
```

## Create your first `ViewProvider`

If you want to open anything to a `Player` you have to create a `ViewProvider` first.

```java
public class MyViewProvider extends ViewProvider {
  
  public MyViewProvider(ViewRegistry viewRegistry) {
    super(registry, ViewBuilder.of(ViewType.SIZE_6_X_9)
      .title("MyMiniMessageTitle"));
  }
}
```

## Open your `ViewProvider`

Now you can create a new instance of `MyViewProvider` and open it to any `Player`.

```java
ViewRegistry viewRegistry = YOUR_VIEW_REGISTRY_INSTANCE;
Player player = ANY_MINESTOM_PLAYER;

MyViewProvider myViewProvider = new MyViewProvider(viewRegistry);
myViewProvider.open(player);
```
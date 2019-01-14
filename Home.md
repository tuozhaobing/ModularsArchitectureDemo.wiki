Welcome to the ModularsArchitectureDemo wiki!

  the purpose of this project is providing a method of how to organize multi-modules in android project.

  as we all know,As projects become more complex and increasing number of developers,we must learn to make everyone developer's job content independent of others,One way to achieve this goal is being called **multi-module architecture** which make us work in modules of each other and when we want to publish project we can compile all modules together.

  every module means an independent android project,we can coding ,test and debugging on it.All modules can be divided into two categories，One is the basic module,in its `build.gradle` files that be declare as an library use `apply plugin: 'com.android.library'`，the other is business modules,in its `build.gradle` files that be dynamic defined build types,when we want to compile this module independent that be declare as an application use `apply plugin: 'com.android.application'` otherwise that be declare as an library use `apply plugin: 'com.android.library'`.
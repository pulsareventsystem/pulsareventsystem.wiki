#Pulsar Event System
##I. About

> **Pulsar Event System** is a plugin for Unity game engine which uses a PubSub framework for sending and receiving events. This plugin enforces basic concepts such as _**Pulsars**_, _**Beams**_, _**Clusters**_ and _**Observers**_ to simplify an event-driven codebase. A full-fledged event system helps decoupling your codebase to achieve a flexible and maintainable game project. Pulsar event system makes it easy for you to clearly define, maintain and implement events in your game.

##II. Concepts

* ####Pulsars

     > Pulsar, short for pulsating radio star, is the part of this event system that allows events to be published. Each Pulsar provides methods to instantly create and send customized events which are defined based on your game architecture.

* ####Beams

     > Beams are the representation of events that are published / received over your event-driven codebase. A single beam can be emitted by a Pulsar and can carry multiple properties which can be any type of data. 

* ####Clusters

     > Clusters help organize Pulsars by grouping them together.

* ####Observers

     > Observers gives the ability to keep track of beams that are emitted by Pulsars. Each observer provides a way to access callbacks which are triggered when beams are captured from a specific pulsar cluster.

##III. Usage



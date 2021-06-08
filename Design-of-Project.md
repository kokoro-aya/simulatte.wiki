# Design of project

Here's an explaination of the project at the point of view of packages and classes.

Only those classes with business logic are represented. All enum classes are ignored.

-   `org.ironica`

    -   `routes` contains logics on routing

        -   `PlaygroundRoutes.kt`

            This file exposes an extension of Route, `getPlaygroundRoute` that handles the reception of request, the bootstrap of the `Bridge` and use `call` method to send response to the network. Another extension allows to register the route into the routes.

    -   `simulatte` contains core features of Simulatte

        -   `app` main entrances for the application

            -   `Application.kt`, the default main entrance for the application. It handles additional parameters passed by end user and pass them into the module, or print out the `about` message if the user supplies `about` as a parameter.
            -   `Calc.kt` provides a simple playground for the calculation. It resembles to `Bridge` but doesn't call the Ktor module. The idea is not to interact with playground objects but just to test the DSL language features and use some simple `console.log()` functions.

        -   `bridge` connects the Ktor routing interface to the playground data structure and make usage of codegen and eval engine

            -   Contains all definitions of data classes that are used by `IncomingData`.

            -   `SimulatteBridge` serves as a bridge between the playground and outside, it validates the incoming data then converts them into data that could be handled by playground. It exposes the only API `start()` which itself will call first the codegen engine to convert data into string representation, then build up the boilerplate and call the eval engine to evaluate the code snippet, and handles the returned result.

                At the stage of homemade DSL the `bridge` also initializes the playground instance and the corresponding `Manager`, these tasks are now delegated to the codegen engine.

        -   `internal` represents the layout of Kotlin DSL

            -   Contains all classes and objects that could be used directly in `Builder`. See [Exposed API](https://github.com/Ironica/simulatte/wiki/Exposed-API) for more info.

            -   `Character` interface specifies all actions that could be done via any class that implements this interface. It gives default implementations for all methods.

                This interface is mixined by:

                -   `Player` class, it doesn't provide any more actions and corresponds to the specification of a Player object.
                -   `Specialist` class which provides some more actions and corresponds to the specification of a Specialist object.

            -   `SimulatteBuilder.kt` includes a class `SimulatteBuilder` and a function `play(manager:initializer:)`.

                -   `SimulatteBuilder` class describes a DSL executing context and provides all methods available to initialize objects (with or without actions) and several properties to allow end user to keep in trace with the playground.

                -   `fun play(manager: AbstractManager, initializer: SimulatteBuilder.() -> Unit): SimulatteBuilder`, the entry point to initialize a `Builder` and pass user's code into the context of `Builder`. It returns a `Builder` object so that we could invoke its methods for further treatment.

                    Notice that in Kotlin the second parameter, as a code block, could be extracted to a dangling codeblock after the function call parameters. like this:

                    ```kotlin
                    play(manager, { /* code_block */})
                    // is equivalent to
                    play(manager) {
                      /* code_block */
                    }
                    ```

                    With the method chaining, this is the basis of almost all construction of Kotlin DSLs.

            -   Singleton objects such as `console` and `world`

                Their singleton property are ensured by the implementation within the `Builder`.

                -   `World` class provides all actions corresponding to the changes of the playground in a creative game mode. This object is only available in creative mode.
                -   `Console` class provides a `log(vararg arg:)` method for printing out the user's input. A variant of `log` method is `logln(vararg arg:)` which prints a new line at the end.

        -   `manager` handles every action of characters, and is binded to the post treatment for each turn, it attributes available character slot to create a character instance

            -   `AbstractManager` interface defines the behaviour of a `Manager` and provide default implementation for each action. It's mixined by the following classes:
                -   `DefaultManager` which initializes an `AbstractManager` but doesn't provide anything new.
                -   `CreativeManager` which comes with some own actions for the creative game mode.

        -   `payloads` defines the data structures that will be used for sending responses to the client. Most of these definitions are quite similar to the incoming data. See [Data Structure](https://github.com/Ironica/simulatte/wiki/Data-Structure) for more information.

            -   `payloadStorage.kt` defines the `payloadStorage` and `statusStorage` that uses the ThreadLocal feature of Java to provide a thread level global variable implementation which is separated from one thread to another.

        -   `playground` is the core package that contains definitions of playground data and implementation of the playground.

            -   `characters` package contains specification and implementations of characters that could be used directly by the playground.

                Notice the difference between these `Instantialized` characters and `Character` from `internal` package. Besides, each `Character` class in `internal` package correspond to a `Instantialized` character class in this package.

                -   `AbstractCharacter` declares what should be implemented by a `Instantialized` character class and provides a default implementation for every methods of it. It also specifies a conformance to `StringRepresentable` interface without providing an implementation.

                    It's mixined by `InstantializedPlayer` and `InstantializedSpecialist` classes which instantialize this interface and might provide some more actions.

            -   `datas` package contains data structures that is used by playground. 

                -   `Coordinate` data class is heavily used in other packages as it provides a layout for a coordinate.

            -   `Playground` class simulates a playground. This class provides all implementations for every actions triggered by all actors. Every action of a `Manager` is delegated to an implementation here.

        -   `simulas` package provides a codegen engine and an eval engine for the usage in `bridge`.

            -   `Cocoa.kt` provides a `Cocoa` class that makes usage of KotlinPoet and provides a declarative style API for the codegen.
                -   `wrapCode()` extension function provides a boilerplate to be concatenated with user's input to construct the full executable code, along with the codegen.
            -   `EvalRunner` class makes usage of KiShell, sets up the evaling environment, handles different scenarios and provides an only API that is used to launch the eval engine. This class is implemented with help of @Dylech30th.

    -   `utils`

        -   `StringRepresentable`, an interface that defines `stringRepresentation` which is used in the codegen procedure. Every class conforms to this interface must provide an implementation that allows to output the class as its constructor is.
        -   `UtilFuns.kt` regroups several helper functions.

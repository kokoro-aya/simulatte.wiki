Get the server from the [Release](https://github.com/kokoro-aya/amatsukaze/releases)

To run the server, open the terminal, change the directory to the folder where the server.jar is downloaded.

Then copy and run this command:

`java -cp server.jar org.ironica.amatsukaze.ApplicationKt`

or simply `java -jar server.jar`

The server is now set up and you can feed the server with prepared data to evaluate the playground or test other features.

You can use the server with my [Bridge](https://github.com/kokoro-aya/playground-json-bridge) to set up a testing environment for the DSL and the playground.

Warning: 

* The server will print a lot of stuff, they are for the purpose of debug. Please launch the server in an individual window of your terminal.
* You might need to click Ctrl + C or Ctrl + D for several times to quit the application.
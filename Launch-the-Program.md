[Get the server from this link](https://github.com/kokoro-aya/amatsukaze/releases/tag/1.1.0-pre) (if there are any new version I will put them here and update this article)

To run the server, open the terminal, change the directory to the folder where the server.jar is downloaded.

Then copy and run this command:

`~~java -cp server.jar org.ironica.amatsukaze.ApplicationKt~~`

`java -jar server-1.1.0-SNAPSHOT-all.jar`

The server is now set up and you can feed the server with prepared data to evaluate the playground or test other features.

Attention: 

* ~~The server will print a lot of stuff, they are for the purpose of debug. Please launch the server in an individual window of your terminal.~~
* Append argument `debug` and/or `stdout` to allow the server to output stuff.
* You might need to click Ctrl + C or Ctrl + D for several times to quit the application.
## ZeroMQ Python Communication 

* I was recently introduced to [ZeroMQ](https://href.li/?http://zeromq.org/) it is a distributed messaging system that allows developers to connect code in any language. In this example we will connect a simple Python program with a simple C++ program. We will be doing this in MacOS. We’ll start by creating the ‘client’ application in python by doing the following:

Create client app in Python
Open the 'Terminal’ app and type
* pip install pyzmq 2. Now navigate to your 'Desktop’ and type * touch client.py 3. Now open 'client.py’ in a text editor or in my case [PyCharm IDE](https://href.li/?https://www.jetbrains.com/pycharm/) 4. Type the following code into the document

      import zmq

      context = zmq.Context()
      socket = context.socket(zmq.REQ)
      port = "5555"
      socket.connect ("tcp://localhost:%s" % port)

      for i in range (1,10):
          socket.send ("saying hello from python")
          message = socket.recv()
          print "Received reply from server:", message
Now save this document and back to 'Terminal’ navigate to your 'Desktop’ (where you made the client.py file) and run the code by typing:
* python client.py

Create server app in C++
In my case I followed a great tutorial [here](https://href.li/?http://davidraleigh.io/getting-started-with-zeromq-omq/) but I will explain the same in the following steps.
Open up 'Terminal’ and type (note: you will need [Homebrew](https://href.li/?https://brew.sh/)) brew install --universal zeromq
Now open up Xcode and create a command line program.
In Xcode update your 'Header Search Paths’ with /usr/local/include
In Xcode update your 'Library Search Paths’ with /usr/local/lib
In Xcode update you 'Other Linker Flags’ with -lzmq
In your xcode project change the 'main.cpp’ to 'hwswerver.cpp’ and type the following code into that file:

`#include `
`#include `
`#include `

`int main() {`
    `//  Prepare our context and socket`
    `zmq::context_t context(1);`
    `zmq::socket_t socket(context, ZMQ_REP);`
    `socket.bind("tcp://*:5555");`

    `// forever loop`
    `while (true) {`
        `zmq::message_t request;`

        `//  Wait for next request from client`
        `socket.recv(&request);`
        `std::string replyMessage = std::string(static_cast(request.data()), request.size());`
        `//        std::string replyMessage = std::string((request.data())., request.size());`
        `// Print out received message`
        `std::cout << "Received from client: " + replyMessage << std::endl;`

        `//  See the gradual sending/replying from client`
        `sleep(1);`

        `//  Send reply back to client`
        `std::string msgToClient("greeting from C++");`
        `zmq::message_t reply(msgToClient.size());`
        `memcpy((void *) reply.data(), (msgToClient.c_str()), msgToClient.size());`
        `socket.send(reply);`
    `}`
    `return 0;`
`}`
Build and Run your C++ program and you should see the following messages in your terminal window that is running your 'client.py’

* Received reply from server: greeting from C++ 9. Note: if you’re not able to build make sure to revisit steps 4,5,6 10. Note: if you don’t receive messages in your client.py app make sure you have the correct PORT number 5555 between both programs
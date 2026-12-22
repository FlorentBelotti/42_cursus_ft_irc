<div align="left">

### 42_cursus_ft_irc![---------------------------------------------------](https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png)

![C++](https://img.shields.io/badge/c++-%2300599C.svg?style=for-the-badge&logo=c%2B%2B&logoColor=white)

<nav>

### Summary![---------------------------------------------------](https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png)

<ul>
    <li><a href="#introduction">Introduction</a></li>
    <li><a href="#common-instructions">Common Instructions</a></li>
    <li><a href="#mandatory-part">Mandatory Part</a></li>
    <li><a href="#bonus-part">Bonus Part</a></li>
    <li><a href="#code-overview">Code Overview</a></li>
    <li><a href="#organization-and-task-distribution">Organization and Task Distribution</a></li>
    <li><a href="#execution-breakdown">Execution Breakdown</a></li>
    <li><a href="#conclusion">Conclusion</a></li>
    <li><a href="#thanks">Thanks</a></li>
</ul>
</nav>

### Introduction![---------------------------------------------------](https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png)
<section id="introduction">

<div align="justify">

The IRC project is about creating a simple IRC server that can handle multiple clients, channels, and basic IRC commands. This project helps in understanding network programming, socket handling, and the IRC protocol by implementing a functional IRC server.

Our reference client is <a href="https://github.com/hexchat/hexchat">Hexchat</a>.

</div>
</section>

### Common Instructions![---------------------------------------------------](https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png)
<section id="common-instructions">

<ul>
    <li>The project must be written in C++98 and compile with <code>c++</code> and the flags <code>-Wall -Wextra -Werror</code>, as well as with <code>-std=c++98</code>.</li>
    <li>The program must not crash in any circumstances, even when it runs out of memory, and must not quit unexpectedly.</li>
    <li>A Makefile must be provided, with at least the rules <code>$(NAME)</code>, <code>all</code>, <code>clean</code>, <code>fclean</code> and <code>re</code>, and must not relink.</li>
    <li>External libraries and Boost are forbidden.</li>
</ul>
</section>

### Mandatory Part![---------------------------------------------------](https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png)
<section id="mandatory-part">

<p>The server is started as <code>./ircserv &lt;port&gt; &lt;password&gt;</code> and must implement the following features:</p>
<ul>
    <li>Handle multiple clients simultaneously, without ever hanging.</li>
    <li>No forking: all I/O operations are non-blocking and go through a single <code>poll()</code> (or equivalent, such as <code>epoll</code>).</li>
    <li>Communicate with clients over TCP/IP, and accept a real IRC client (the reference client) without error.</li>
    <li>Support basic IRC commands: <code>PASS</code>, <code>NICK</code>, <code>USER</code>, <code>JOIN</code>, <code>PART</code>, <code>PRIVMSG</code>, <code>QUIT</code>.</li>
    <li>Manage multiple channels and allow clients to join and leave channels.</li>
    <li>Broadcast messages to all clients in a channel.</li>
    <li>Handle private messages between clients.</li>
    <li>Distinguish channel operators from regular users, with the operator commands <code>KICK</code>, <code>INVITE</code>, <code>TOPIC</code> and <code>MODE</code> (modes <code>i</code>, <code>t</code>, <code>k</code>, <code>o</code> and <code>l</code>).</li>
</ul>
</section>

### Bonus Part![---------------------------------------------------](https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png)
<section id="bonus-part">

<p>The bonus part adds two features:</p>
<ul>
    <li>A bot. Ours answers the commands <code>!hello</code>, <code>!help</code> and <code>!leave</code> sent in a channel.</li>
    <li>File transfer, using the DCC protocol.</li>
</ul>
</section>

### Code Overview![---------------------------------------------------](https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png)
<section id="code-overview">

<h3>Server</h3>
<p>The server part of the IRC project includes the following files:</p>
<ul>
    <li><code>main.cpp</code>: Checks the arguments, creates the server, installs the <code>SIGINT</code> and <code>SIGQUIT</code> handlers and starts the server loop.</li>
    <li><code>Sources/Server/Server.cpp</code>: Main server logic: the <code>epoll_wait</code> loop, new client connections, splitting of incoming messages into commands and cleanup on disconnection.</li>
    <li><code>Sources/Server/serverSocket.cpp</code>: Functions for setting up the non-blocking listening socket and the epoll instance, with an error message for each step.</li>
    <li><code>Sources/Server/ServerCommand.cpp</code>: Recognizes the IRC commands and dispatches them to the client.</li>
</ul>

<h3>Client</h3>
<p>The client part of the IRC project includes the following files:</p>
<ul>
    <li><code>Sources/Client/Client.cpp</code>: Client class implementation: identity, login status, password tries, joined channels and message sending.</li>
    <li><code>Sources/Client/ClientCommand.cpp</code>: One function per command (<code>PASS</code>, <code>NICK</code>, <code>USER</code>, <code>JOIN</code>, <code>PART</code>, <code>PRIVMSG</code>, <code>QUIT</code>, <code>TOPIC</code>, <code>INVITE</code>, <code>KICK</code>, <code>MODE</code>), with argument checks and usage messages.</li>
</ul>

<h3>Channel</h3>
<p>The channel part of the IRC project includes the following files:</p>
<ul>
    <li><code>Sources/Channel/Channel.cpp</code>: Channel class implementation: members, operators, invited clients, topic, password and user limit, and message broadcasting.</li>
</ul>

<h3>Bot</h3>
<p>The bot part of the IRC project includes the following files:</p>
<ul>
    <li><code>Sources/Bot/Bot.cpp</code>: Bot class, derived from <code>Client</code>. It joins a channel the first time one of its commands is sent there, and answers in the channel.</li>
</ul>

<h3>Tests</h3>
<ul>
    <li><code>Client_tester/</code>: A small C++ client, built with its own Makefile, that sends a series of messages to the server.</li>
    <li><code>script.py</code>: Connects to the server with <code>nc</code> on port 5555 and sends a few commands.</li>
</ul>

<h3>Usage</h3>
<p>The server uses epoll, so it builds on Linux. The Makefile names the executable <code>ft_irc</code>:</p>
<ol>
    <li><code>make</code></li>
    <li><code>./ft_irc &lt;port&gt; &lt;password&gt;</code></li>
    <li>Connect with Hexchat or <code>nc</code>, then log in with <code>PASS &lt;password&gt;</code> before joining a channel or sending messages.</li>
</ol>
</section>

### Organization and Task Distribution![---------------------------------------------------](https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png)
<section id="organization-and-task-distribution">

<p>ft_irc is a team project: the Makefile lists three authors. Almost all the commits of this repository come from my account, and <a href="https://github.com/romlambe">romlambe</a> pushed the update of the command error messages.</p>
</section>

### Execution Breakdown![---------------------------------------------------](https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png)
<section id="execution-breakdown">

<p>For this project, we divided the execution into several main parts:</p>
<ol>
    <li>
        <strong>Server Setup:</strong>
        <p>Setting up the server involved configuring sockets, managing epoll events, and handling client connections. This part required a solid understanding of network programming and socket handling.</p>
    </li>
    <li>
        <strong>Command Handling:</strong>
        <p>Implementing the IRC commands required careful parsing and processing of client messages. We implemented commands such as <code>NICK</code>, <code>USER</code>, <code>JOIN</code>, <code>PART</code>, <code>PRIVMSG</code>, and <code>QUIT</code>, then the operator commands <code>TOPIC</code>, <code>INVITE</code>, <code>KICK</code> and <code>MODE</code>.</p>
    </li>
    <li>
        <strong>Channel Management:</strong>
        <p>Managing channels involved handling client joins and leaves, broadcasting messages to all clients in a channel, and maintaining a list of active channels.</p>
    </li>
    <li>
        <strong>Bot Implementation:</strong>
        <p>We implemented a simple bot that responds to specific commands such as <code>!hello</code>. The bot was designed to join channels and interact with clients based on predefined commands.</p>
    </li>
    <li>
        <strong>File Transfer:</strong>
        <p>For file transfer, the server recognizes the DCC requests sent with <code>PRIVMSG</code> and forwards them to the target as CTCP messages. The file itself then travels directly between the two clients.</p>
    </li>
</ol>
</section>

### Conclusion![---------------------------------------------------](https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png)
<section id="conclusion">

<p>Overall, the IRC project was a valuable learning experience that provided a deep understanding of network programming and the IRC protocol. It was a challenging project that required careful planning, thorough testing, and effective collaboration. The skills and knowledge gained from this project will be invaluable in future endeavors.</p>
</section>

### Thanks![---------------------------------------------------](https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png)
<section id="thanks">

<p>
To <a href="https://github.com/ThomasRibalta">ThomasRibalta</a>: who provided guidance on the use of Hexchat.
</p>
<p>
To <a href="https://github.com/nargin">Nargin</a>: who provided guidance on the project structure.
</p>
<p>
To <a href="https://github.com/romlambe">Romlamb</a>: my mate who supported me for the entire project.
</p>
</section>

</div>

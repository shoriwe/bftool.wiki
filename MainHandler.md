<body>
<main>
<article id="content">
<header>
<h1 class="title">Module <code>bftool.MainHandler</code></h1>
</header>
<section id="section-intro">
<details class="source">
<summary>
<span>Expand source code</span>
</summary>
<pre><code class="python">import multiprocessing
import time
import threading
import sys
import bftool
import bftool.ArgumentConstructor
import bftool.WordlistHandler
import bftool.ProcessHandler


# High level class to handle the distribution of execution of a python function
class MainHandler(object):
    &#34;&#34;&#34;This class provide a high level interface for the execution distribution of a python function, it is
    the main core of the module&#34;&#34;&#34;
    def __init__(self):
        # Wordlist distributed processes
        self.__processes = []
        self.__print_queue = multiprocessing.Queue()
        self.__finish = False

    # Use this in win32 system as it has trouble using multiprocessing.Process().start()
    def start_win32_process(self, process: multiprocessing.Process):
        &#34;&#34;&#34;Only a Windows friendly way to start a process

        Arguments:
            - process: process to start
        &#34;&#34;&#34;
        process_thread = threading.Thread(target=process.run, )
        self.__processes.append(process_thread)

    # Use this function to handle prints
    def print_queue_handler(self):
        &#34;&#34;&#34;This need to run in the background as it is the one that print all
        the results that the print_queue contains&#34;&#34;&#34;
        while not self.__finish:
            print(self.__print_queue.get())
        while not self.__print_queue.empty():
            print(self.__print_queue.get())

    # Use this function to start bftool
    def main(self, arguments: bftool.ArgumentConstructor.Arguments = None):
        &#34;&#34;&#34;This function activates the MainHandler, It distributes the function in the
         specified processes and threads. To understand how it&#39;s arguments can be prepared, please check
         `bftool.ArgumentConstructor.Arguments`

         Arguments:
             - arguments: bftool.ArgumentConstructor.Arguments
        &#34;&#34;&#34;
        total_time = time.time()
        # If the user use bftool as a module he may want to specify a custom set of arguments
        if arguments is None:
            arguments = bftool.get_arguments()

        # Get the function to be used by the handlers
        function_ = arguments.function

        # Thanks to this it is possible to distribute the input arguments to multiple threads in a thread safe manner
        wordlist_queue = multiprocessing.Queue()

        # Start filling the queue with the arguments for the functions
        wordlist_queue_thread = threading.Thread(target=bftool.arguments_queue_handler,
                                                 args=(wordlist_queue, arguments.wordlist_handler)
                                                 )
        wordlist_queue_thread.start()

        self.__print_queue.put(&#34;--- Starting child processes ---&#34;)
        # Start the pring queue handler
        print_queue_thread = threading.Thread(target=self.print_queue_handler, )
        print_queue_thread.start()

        processes_setup_time = time.time()

        # Preparing all child processes
        for index in range(1, arguments.maximum_number_of_concurrent_processes+1):
            process_handler = bftool.ProcessHandler.ProcessHandler(index, function_, wordlist_queue,
                                                                   arguments.maximum_number_of_process_threads,
                                                                   arguments.fuzzing_mode,
                                                                   self.__print_queue)
            if sys.platform == &#34;win32&#34;:
                self.start_win32_process(process_handler)
            else:
                self.__processes.append(process_handler)

            self.__print_queue.put(f&#34;* Process with ID {index} - Prepared&#34;)
        processes_setup_time = time.time() - processes_setup_time
        self.__print_queue.put(&#34;--- All processes were prepared ---&#34;)
        self.__print_queue.put(&#34;--- Waiting to finish ---&#34;)
        fuzzing_time = time.time()
        # Starting all the processes
        for process in self.__processes:
            process.start()
        # Waiting all processes to finish
        for process_handler in self.__processes:
            process_handler.join()
        fuzzing_time = time.time() - fuzzing_time
        wordlist_queue_thread.join()
        total_time = time.time() - total_time
        self.__print_queue.put(&#34;--- END ---&#34;)
        self.__print_queue.put(f&#34;Time setting up the processes: {processes_setup_time}&#34;)
        self.__print_queue.put(f&#34;Time fuzzing: {fuzzing_time}&#34;)
        self.__print_queue.put(f&#34;Total time: {total_time}&#34;)
        # Kill switch
        self.__finish = True
        print_queue_thread.join()
        exit(0)</code></pre>
</details>
</section>
<section>
</section>
<section>
</section>
<section>
</section>
<section>
<h2 class="section-title" id="header-classes">Classes</h2>
<dl>
<dt id="bftool.MainHandler.MainHandler"><code class="flex name class">
<span>class <span class="ident">MainHandler</span></span>
</code></dt>
<dd>
<div class="desc"><p>This class provide a high level interface for the execution distribution of a python function, it is
the main core of the module</p></div>
<details class="source">
<summary>
<span>Expand source code</span>
</summary>
<pre><code class="python">class MainHandler(object):
    &#34;&#34;&#34;This class provide a high level interface for the execution distribution of a python function, it is
    the main core of the module&#34;&#34;&#34;
    def __init__(self):
        # Wordlist distributed processes
        self.__processes = []
        self.__print_queue = multiprocessing.Queue()
        self.__finish = False

    # Use this in win32 system as it has trouble using multiprocessing.Process().start()
    def start_win32_process(self, process: multiprocessing.Process):
        &#34;&#34;&#34;Only a Windows friendly way to start a process

        Arguments:
            - process: process to start
        &#34;&#34;&#34;
        process_thread = threading.Thread(target=process.run, )
        self.__processes.append(process_thread)

    # Use this function to handle prints
    def print_queue_handler(self):
        &#34;&#34;&#34;This need to run in the background as it is the one that print all
        the results that the print_queue contains&#34;&#34;&#34;
        while not self.__finish:
            print(self.__print_queue.get())
        while not self.__print_queue.empty():
            print(self.__print_queue.get())

    # Use this function to start bftool
    def main(self, arguments: bftool.ArgumentConstructor.Arguments = None):
        &#34;&#34;&#34;This function activates the MainHandler, It distributes the function in the
         specified processes and threads. To understand how it&#39;s arguments can be prepared, please check
         `bftool.ArgumentConstructor.Arguments`

         Arguments:
             - arguments: bftool.ArgumentConstructor.Arguments
        &#34;&#34;&#34;
        total_time = time.time()
        # If the user use bftool as a module he may want to specify a custom set of arguments
        if arguments is None:
            arguments = bftool.get_arguments()

        # Get the function to be used by the handlers
        function_ = arguments.function

        # Thanks to this it is possible to distribute the input arguments to multiple threads in a thread safe manner
        wordlist_queue = multiprocessing.Queue()

        # Start filling the queue with the arguments for the functions
        wordlist_queue_thread = threading.Thread(target=bftool.arguments_queue_handler,
                                                 args=(wordlist_queue, arguments.wordlist_handler)
                                                 )
        wordlist_queue_thread.start()

        self.__print_queue.put(&#34;--- Starting child processes ---&#34;)
        # Start the pring queue handler
        print_queue_thread = threading.Thread(target=self.print_queue_handler, )
        print_queue_thread.start()

        processes_setup_time = time.time()

        # Preparing all child processes
        for index in range(1, arguments.maximum_number_of_concurrent_processes+1):
            process_handler = bftool.ProcessHandler.ProcessHandler(index, function_, wordlist_queue,
                                                                   arguments.maximum_number_of_process_threads,
                                                                   arguments.fuzzing_mode,
                                                                   self.__print_queue)
            if sys.platform == &#34;win32&#34;:
                self.start_win32_process(process_handler)
            else:
                self.__processes.append(process_handler)

            self.__print_queue.put(f&#34;* Process with ID {index} - Prepared&#34;)
        processes_setup_time = time.time() - processes_setup_time
        self.__print_queue.put(&#34;--- All processes were prepared ---&#34;)
        self.__print_queue.put(&#34;--- Waiting to finish ---&#34;)
        fuzzing_time = time.time()
        # Starting all the processes
        for process in self.__processes:
            process.start()
        # Waiting all processes to finish
        for process_handler in self.__processes:
            process_handler.join()
        fuzzing_time = time.time() - fuzzing_time
        wordlist_queue_thread.join()
        total_time = time.time() - total_time
        self.__print_queue.put(&#34;--- END ---&#34;)
        self.__print_queue.put(f&#34;Time setting up the processes: {processes_setup_time}&#34;)
        self.__print_queue.put(f&#34;Time fuzzing: {fuzzing_time}&#34;)
        self.__print_queue.put(f&#34;Total time: {total_time}&#34;)
        # Kill switch
        self.__finish = True
        print_queue_thread.join()
        exit(0)</code></pre>
</details>

***

<h3>Methods</h3>
<dl>
<dt id="bftool.MainHandler.MainHandler.main"><code class="name flex">
<span>def <span class="ident">main</span></span>(<span>self, arguments: <a title="bftool.ArgumentConstructor.Arguments" href="ArgumentConstructor#bftool.ArgumentConstructor.Arguments">Arguments</a> = None)</span>
</code></dt>
<dd>
<div class="desc"><p>This function activates the MainHandler, It distributes the function in the
specified processes and threads. To understand how it's arguments can be prepared, please check
<code><a title="bftool.ArgumentConstructor.Arguments" href="ArgumentConstructor#bftool.ArgumentConstructor.Arguments">Arguments</a></code></p>
<h2 id="arguments">Arguments</h2>
<ul>
<li>arguments: bftool.ArgumentConstructor.Arguments</li>
</ul></div>
<details class="source">
<summary>
<span>Expand source code</span>
</summary>
<pre><code class="python">def main(self, arguments: bftool.ArgumentConstructor.Arguments = None):
    &#34;&#34;&#34;This function activates the MainHandler, It distributes the function in the
     specified processes and threads. To understand how it&#39;s arguments can be prepared, please check
     `bftool.ArgumentConstructor.Arguments`

     Arguments:
         - arguments: bftool.ArgumentConstructor.Arguments
    &#34;&#34;&#34;
    total_time = time.time()
    # If the user use bftool as a module he may want to specify a custom set of arguments
    if arguments is None:
        arguments = bftool.get_arguments()

    # Get the function to be used by the handlers
    function_ = arguments.function

    # Thanks to this it is possible to distribute the input arguments to multiple threads in a thread safe manner
    wordlist_queue = multiprocessing.Queue()

    # Start filling the queue with the arguments for the functions
    wordlist_queue_thread = threading.Thread(target=bftool.arguments_queue_handler,
                                             args=(wordlist_queue, arguments.wordlist_handler)
                                             )
    wordlist_queue_thread.start()

    self.__print_queue.put(&#34;--- Starting child processes ---&#34;)
    # Start the pring queue handler
    print_queue_thread = threading.Thread(target=self.print_queue_handler, )
    print_queue_thread.start()

    processes_setup_time = time.time()

    # Preparing all child processes
    for index in range(1, arguments.maximum_number_of_concurrent_processes+1):
        process_handler = bftool.ProcessHandler.ProcessHandler(index, function_, wordlist_queue,
                                                               arguments.maximum_number_of_process_threads,
                                                               arguments.fuzzing_mode,
                                                               self.__print_queue)
        if sys.platform == &#34;win32&#34;:
            self.start_win32_process(process_handler)
        else:
            self.__processes.append(process_handler)

        self.__print_queue.put(f&#34;* Process with ID {index} - Prepared&#34;)
    processes_setup_time = time.time() - processes_setup_time
    self.__print_queue.put(&#34;--- All processes were prepared ---&#34;)
    self.__print_queue.put(&#34;--- Waiting to finish ---&#34;)
    fuzzing_time = time.time()
    # Starting all the processes
    for process in self.__processes:
        process.start()
    # Waiting all processes to finish
    for process_handler in self.__processes:
        process_handler.join()
    fuzzing_time = time.time() - fuzzing_time
    wordlist_queue_thread.join()
    total_time = time.time() - total_time
    self.__print_queue.put(&#34;--- END ---&#34;)
    self.__print_queue.put(f&#34;Time setting up the processes: {processes_setup_time}&#34;)
    self.__print_queue.put(f&#34;Time fuzzing: {fuzzing_time}&#34;)
    self.__print_queue.put(f&#34;Total time: {total_time}&#34;)
    # Kill switch
    self.__finish = True
    print_queue_thread.join()
    exit(0)</code></pre>
</details>
</dd>

***

<dd>
<dt id="bftool.MainHandler.MainHandler.print_queue_handler"><code class="name flex">
<span>def <span class="ident">print_queue_handler</span></span>(<span>self)</span>
</code></dt>
<dd>
<div class="desc"><p>This need to run in the background as it is the one that print all
the results that the print_queue contains</p></div>
<details class="source">
<summary>
<span>Expand source code</span>
</summary>
<pre><code class="python">def print_queue_handler(self):
    &#34;&#34;&#34;This need to run in the background as it is the one that print all
    the results that the print_queue contains&#34;&#34;&#34;
    while not self.__finish:
        print(self.__print_queue.get())
    while not self.__print_queue.empty():
        print(self.__print_queue.get())</code></pre>
</details>
</dd>

***

<dt id="bftool.MainHandler.MainHandler.start_win32_process"><code class="name flex">
<span>def <span class="ident">start_win32_process</span></span>(<span>self, process: multiprocessing.context.Process)</span>
</code></dt>
<dd>
<div class="desc"><p>Only a Windows friendly way to start a process</p>
<h2 id="arguments">Arguments</h2>
<ul>
<li>process: process to start</li>
</ul></div>
<details class="source">
<summary>
<span>Expand source code</span>
</summary>
<pre><code class="python">def start_win32_process(self, process: multiprocessing.Process):
    &#34;&#34;&#34;Only a Windows friendly way to start a process

    Arguments:
        - process: process to start
    &#34;&#34;&#34;
    process_thread = threading.Thread(target=process.run, )
    self.__processes.append(process_thread)</code></pre>
</details>
</dd>
</dl>
</dd>
</dl>
</section>
</article>

***

<nav id="sidebar">
<h1>Index</h1>
<div class="toc">
<ul></ul>
</div>
<ul id="index">
<li><h3>Super-module</h3>
<ul>
<li><code><a title="bftool" href="index">bftool</a></code></li>
</ul>
</li>
<li><h3><a href="#header-classes">Classes</a></h3>
<ul>
<li>
<h4><code><a title="bftool.MainHandler.MainHandler" href="#bftool.MainHandler.MainHandler">MainHandler</a></code></h4>
<ul class="">
<li><code><a title="bftool.MainHandler.MainHandler.main" href="#bftool.MainHandler.MainHandler.main">main</a></code></li>
<li><code><a title="bftool.MainHandler.MainHandler.print_queue_handler" href="#bftool.MainHandler.MainHandler.print_queue_handler">print_queue_handler</a></code></li>
<li><code><a title="bftool.MainHandler.MainHandler.start_win32_process" href="#bftool.MainHandler.MainHandler.start_win32_process">start_win32_process</a></code></li>
</ul>
</li>
</ul>
</li>
</ul>
</nav>
</main>
<footer id="footer">
<p>Generated by <a href="https://pdoc3.github.io/pdoc"><cite>pdoc</cite> 0.8.1</a>.</p>
</footer>
</body>
</html>
<body>
<main>
<article id="content">
<header>
<h1 class="title">Module <code>bftool.ProcessHandler</code></h1>
</header>
<section id="section-intro">
<details class="source">
<summary>
<span>Expand source code</span>
</summary>
<pre><code class="python">import threading
import types
import multiprocessing
import queue
import bftool
import bftool.Modes
import bftool.WordlistHandler
import bftool.ThreadHandler


# This class is a high level API implemented by inheritance with the python multiprocessing.Process
class ProcessHandler(multiprocessing.Process):
    &#34;&#34;&#34;This class provide a high level API to handle the distribution of threads inside a independent process&#34;&#34;&#34;
    def __init__(self, process_id: int, function_: types.FunctionType, wordlist_queue: multiprocessing.Queue,
                 max_threads: int, mode: int, print_queue):
        &#34;&#34;&#34;
            - process_id: ID of the process
            - function_: function that is goning to be passed to the threads
            - wordlist_queue: the master wordlist queue
            - max_threads: The maximum number of concurrent threads for this process
            - mode: The mode in which distribute the execution
            - print_queue: master print queue
        &#34;&#34;&#34;
        multiprocessing.Process.__init__(self)
        self.__process_id = process_id
        self.__function = function_
        self.__wordlist_queue = wordlist_queue
        self.__active_threads = 0
        self.__max_threads = max_threads
        self.__mode = mode
        self.__threads_queue = queue.Queue()
        self.__print_queue = print_queue

    # Handler for the wordlist mode
    def _wordlist_block_mode(self):
        &#34;&#34;&#34;This is used when the user specify the mode WORDLIST, it spawns independent threads that handle function&#34;&#34;&#34;
        for index in range(self.__max_threads):
            if self.__active_threads &gt; self.__max_threads:
                self.__threads_queue.get().join()
                self.__active_threads -= 1
            wordlist_block_thread = bftool.ThreadHandler.ThreadHandler(self.__wordlist_queue,
                                                                       self.__function, self.__print_queue)
            self.__threads_queue.put(wordlist_block_thread)
            wordlist_block_thread.start()
            self.__active_threads += 1
        while self.__active_threads &gt; 0:
            self.__threads_queue.get().join()
            self.__active_threads -= 1

    # Handler for the execution of the the specified function in a independent thread (ARGUMENTS mode)
    def __arguments_mode_function(self, *args):
        &#34;&#34;&#34;Handler for the execution of the the specified function in a independent thread (`ARGUMENTS` mode)

        Arguments:
            - args: arguments that are going to be passed to the function
        &#34;&#34;&#34;
        result = self.__function(*args)
        if result is not None:
            self.__print_queue.put(result)
        exit(0)

    # Handler for the arguments mode, it spawn an independent thread for each function execution
    def _arguments_block_mode(self):
        &#34;&#34;&#34;Handler for the arguments mode, it spawn an independent thread for each function execution&#34;&#34;&#34;
        while True:
            try:
                arguments = self.__wordlist_queue.get(True, timeout=5)
            except queue.Empty:
                break
            if self.__active_threads &gt;= self.__max_threads:
                # print(self.__active_threads)
                self.__threads_queue.get().join()
                self.__active_threads -= 1
            arguments_thread = threading.Thread(target=self.__arguments_mode_function, args=arguments)
            self.__threads_queue.put(arguments_thread)
            arguments_thread.start()
            self.__active_threads += 1
        while self.__active_threads &gt; 0:
            self.__threads_queue.get().join()
            self.__active_threads -= 1

    # Runner, it start the process
    def run(self):
        &#34;&#34;&#34;Runner, it start the process, if you are in Linux please consider to use `ProcessHandler.start()`, if you are
        in Windows consider tu execute this function in a independent thread with the threading module, it could look
        like this `threading.Thread(target=ProcessHandler.run, args=(*args, **kargs)).start()`&#34;&#34;&#34;
        if self.__mode == bftool.Modes.WORDLIST_BLOCK:
            self._wordlist_block_mode()
        elif self.__mode == bftool.Modes.ARGUMENTS_MODE:
            self._arguments_block_mode()
        else:
            raise KeyError(&#34;Unknown mode supplied&#34;)
        self.__print_queue.put(f&#34;* Process {self.__process_id} - Done&#34;)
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
<dt id="bftool.ProcessHandler.ProcessHandler"><code class="flex name class">
<span>class <span class="ident">ProcessHandler</span></span>
<span>(</span><span>process_id: int, function_: function, wordlist_queue: <bound method BaseContext.Queue of <multiprocessing.context.DefaultContext object at 0x041B8A48>>, max_threads: int, mode: int, print_queue)</span>
</code></dt>
<dd>
<dd>
<div class="desc"><p>This class provide a high level API to handle the distribution of threads inside a independent process</p>
<ul>
<li>process_id: ID of the process</li>
<li>function_: function that is goning to be passed to the threads</li>
<li>wordlist_queue: the master wordlist queue</li>
<li>max_threads: The maximum number of concurrent threads for this process</li>
<li>mode: The mode in which distribute the execution</li>
<li>print_queue: master print queue</li>
</ul></div>
<details class="source">
<summary>
<span>Expand source code</span>
</summary>
<pre><code class="python">class ProcessHandler(multiprocessing.Process):
    &#34;&#34;&#34;This class provide a high level API to handle the distribution of threads inside a independent process&#34;&#34;&#34;
    def __init__(self, process_id: int, function_: types.FunctionType, wordlist_queue: multiprocessing.Queue,
                 max_threads: int, mode: int, print_queue):
        &#34;&#34;&#34;
            - process_id: ID of the process
            - function_: function that is goning to be passed to the threads
            - wordlist_queue: the master wordlist queue
            - max_threads: The maximum number of concurrent threads for this process
            - mode: The mode in which distribute the execution
            - print_queue: master print queue
        &#34;&#34;&#34;
        multiprocessing.Process.__init__(self)
        self.__process_id = process_id
        self.__function = function_
        self.__wordlist_queue = wordlist_queue
        self.__active_threads = 0
        self.__max_threads = max_threads
        self.__mode = mode
        self.__threads_queue = queue.Queue()
        self.__print_queue = print_queue

    # Handler for the wordlist mode
    def _wordlist_block_mode(self):
        &#34;&#34;&#34;This is used when the user specify the mode WORDLIST, it spawns independent threads that handle function&#34;&#34;&#34;
        for index in range(self.__max_threads):
            if self.__active_threads &gt; self.__max_threads:
                self.__threads_queue.get().join()
                self.__active_threads -= 1
            wordlist_block_thread = bftool.ThreadHandler.ThreadHandler(self.__wordlist_queue,
                                                                       self.__function, self.__print_queue)
            self.__threads_queue.put(wordlist_block_thread)
            wordlist_block_thread.start()
            self.__active_threads += 1
        while self.__active_threads &gt; 0:
            self.__threads_queue.get().join()
            self.__active_threads -= 1

    # Handler for the execution of the the specified function in a independent thread (ARGUMENTS mode)
    def __arguments_mode_function(self, *args):
        &#34;&#34;&#34;Handler for the execution of the the specified function in a independent thread (`ARGUMENTS` mode)

        Arguments:
            - args: arguments that are going to be passed to the function
        &#34;&#34;&#34;
        result = self.__function(*args)
        if result is not None:
            self.__print_queue.put(result)
        exit(0)

    # Handler for the arguments mode, it spawn an independent thread for each function execution
    def _arguments_block_mode(self):
        &#34;&#34;&#34;Handler for the arguments mode, it spawn an independent thread for each function execution&#34;&#34;&#34;
        while True:
            try:
                arguments = self.__wordlist_queue.get(True, timeout=5)
            except queue.Empty:
                break
            if self.__active_threads &gt;= self.__max_threads:
                # print(self.__active_threads)
                self.__threads_queue.get().join()
                self.__active_threads -= 1
            arguments_thread = threading.Thread(target=self.__arguments_mode_function, args=arguments)
            self.__threads_queue.put(arguments_thread)
            arguments_thread.start()
            self.__active_threads += 1
        while self.__active_threads &gt; 0:
            self.__threads_queue.get().join()
            self.__active_threads -= 1

    # Runner, it start the process
    def run(self):
        &#34;&#34;&#34;Runner, it start the process, if you are in Linux please consider to use `ProcessHandler.start()`, if you are
        in Windows consider tu execute this function in a independent thread with the threading module, it could look
        like this `threading.Thread(target=ProcessHandler.run, args=(*args, **kargs)).start()`&#34;&#34;&#34;
        if self.__mode == bftool.Modes.WORDLIST_BLOCK:
            self._wordlist_block_mode()
        elif self.__mode == bftool.Modes.ARGUMENTS_MODE:
            self._arguments_block_mode()
        else:
            raise KeyError(&#34;Unknown mode supplied&#34;)
        self.__print_queue.put(f&#34;* Process {self.__process_id} - Done&#34;)
        exit(0)</code></pre>
</details>
<h3>Ancestors</h3>
<ul class="hlist">
<li>multiprocessing.context.Process</li>
<li>multiprocessing.process.BaseProcess</li>
</ul>

***

<h3>Methods</h3>
<dl>
<dt id="bftool.ProcessHandler.ProcessHandler.run"><code class="name flex">
<span>def <span class="ident">run</span></span>(<span>self)</span>
</code></dt>
<dd>
<div class="desc"><p>Runner, it start the process, if you are in Linux please consider to use <code>ProcessHandler.start()</code>, if you are
in Windows consider tu execute this function in a independent thread with the threading module, it could look
like this <code>threading.Thread(target=ProcessHandler.run, args=(*args, **kargs)).start()</code></p></div>
<details class="source">
<summary>
<span>Expand source code</span>
</summary>
<pre><code class="python">def run(self):
    &#34;&#34;&#34;Runner, it start the process, if you are in Linux please consider to use `ProcessHandler.start()`, if you are
    in Windows consider tu execute this function in a independent thread with the threading module, it could look
    like this `threading.Thread(target=ProcessHandler.run, args=(*args, **kargs)).start()`&#34;&#34;&#34;
    if self.__mode == bftool.Modes.WORDLIST_BLOCK:
        self._wordlist_block_mode()
    elif self.__mode == bftool.Modes.ARGUMENTS_MODE:
        self._arguments_block_mode()
    else:
        raise KeyError(&#34;Unknown mode supplied&#34;)
    self.__print_queue.put(f&#34;* Process {self.__process_id} - Done&#34;)
    exit(0)</code></pre>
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
<h4><code><a title="bftool.ProcessHandler.ProcessHandler" href="#bftool.ProcessHandler.ProcessHandler">ProcessHandler</a></code></h4>
<ul class="">
<li><code><a title="bftool.ProcessHandler.ProcessHandler.run" href="#bftool.ProcessHandler.ProcessHandler.run">run</a></code></li>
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
<body>
<main>
<article id="content">
<header>
<h1 class="title">Module <code>bftool.ThreadHandler</code></h1>
</header>
<section id="section-intro">
<details class="source">
<summary>
<span>Expand source code</span>
</summary>
<pre><code class="python">import threading
import types
import queue
import multiprocessing


# Only a way to handle threads inside processes (useful when can read the entire wordlist)
class ThreadHandler(threading.Thread):
    &#34;&#34;&#34;Independent Thread, that did not spawn a independent thread for each function execution as it is in self the thread
    that calls it, in other words, it is the equivalent of `bftool.ProcessHandler` in arguments mode but without spawning
    an independent thread for each function call&#34;&#34;&#34;
    def __init__(self, wordlist_queue: multiprocessing.Queue,
                 function_: types.FunctionType, print_queue: multiprocessing.Queue):
        &#34;&#34;&#34;
            - wordlist_queue: the master wordlist queue
            - function_: the function that is going to be executed
            - print_queue: the printing queue to put the results
        &#34;&#34;&#34;
        # Initialize the original thread elements
        threading.Thread.__init__(self)
        self.__wordlist_queue = wordlist_queue
        self.__function = function_
        self.__print_queue = print_queue

    # Thread runner
    def run(self):
        &#34;&#34;&#34;This function is executed when the user calls `ThreadHandler.start()`&#34;&#34;&#34;
        while True:
            try:
                arguments = self.__wordlist_queue.get(True, timeout=5)
            except queue.Empty:
                break
            result = self.__function(*arguments)
            if result is not None:
                self.__print_queue.put(result)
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
<dt id="bftool.ThreadHandler.ThreadHandler"><code class="flex name class">
<span>class <span class="ident">ThreadHandler</span></span>
<span>(</span><span>wordlist_queue: <bound method BaseContext.Queue of <multiprocessing.context.DefaultContext object at 0x041B8A48>>, function_: function, print_queue: <bound method BaseContext.Queue of <multiprocessing.context.DefaultContext object at 0x041B8A48>>)</span>
</code></dt>
<dd>
<dd>
<div class="desc"><p>Independent Thread, that did not spawn a independent thread for each function execution as it is in self the thread
that calls it, in other words, it is the equivalent of <code><a title="bftool.ProcessHandler" href="ProcessHandler">bftool.ProcessHandler</a></code> in arguments mode but without spawning
an independent thread for each function call</p>
<ul>
<li>wordlist_queue: the master wordlist queue</li>
<li>function_: the function that is going to be executed</li>
<li>print_queue: the printing queue to put the results</li>
</ul></div>
<details class="source">
<summary>
<span>Expand source code</span>
</summary>
<pre><code class="python">class ThreadHandler(threading.Thread):
    &#34;&#34;&#34;Independent Thread, that did not spawn a independent thread for each function execution as it is in self the thread
    that calls it, in other words, it is the equivalent of `bftool.ProcessHandler` in arguments mode but without spawning
    an independent thread for each function call&#34;&#34;&#34;
    def __init__(self, wordlist_queue: multiprocessing.Queue,
                 function_: types.FunctionType, print_queue: multiprocessing.Queue):
        &#34;&#34;&#34;
            - wordlist_queue: the master wordlist queue
            - function_: the function that is going to be executed
            - print_queue: the printing queue to put the results
        &#34;&#34;&#34;
        # Initialize the original thread elements
        threading.Thread.__init__(self)
        self.__wordlist_queue = wordlist_queue
        self.__function = function_
        self.__print_queue = print_queue

    # Thread runner
    def run(self):
        &#34;&#34;&#34;This function is executed when the user calls `ThreadHandler.start()`&#34;&#34;&#34;
        while True:
            try:
                arguments = self.__wordlist_queue.get(True, timeout=5)
            except queue.Empty:
                break
            result = self.__function(*arguments)
            if result is not None:
                self.__print_queue.put(result)
        exit(0)</code></pre>
</details>
<h3>Ancestors</h3>
<ul class="hlist">
<li>threading.Thread</li>
</ul>

***

<h3>Methods</h3>
<dl>
<dt id="bftool.ThreadHandler.ThreadHandler.run"><code class="name flex">
<span>def <span class="ident">run</span></span>(<span>self)</span>
</code></dt>
<dd>
<div class="desc"><p>This function is executed when the user calls <code>ThreadHandler.start()</code></p></div>
<details class="source">
<summary>
<span>Expand source code</span>
</summary>
<pre><code class="python">def run(self):
    &#34;&#34;&#34;This function is executed when the user calls `ThreadHandler.start()`&#34;&#34;&#34;
    while True:
        try:
            arguments = self.__wordlist_queue.get(True, timeout=5)
        except queue.Empty:
            break
        result = self.__function(*arguments)
        if result is not None:
            self.__print_queue.put(result)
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
<h4><code><a title="bftool.ThreadHandler.ThreadHandler" href="#bftool.ThreadHandler.ThreadHandler">ThreadHandler</a></code></h4>
<ul class="">
<li><code><a title="bftool.ThreadHandler.ThreadHandler.run" href="#bftool.ThreadHandler.ThreadHandler.run">run</a></code></li>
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
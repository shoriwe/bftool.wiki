<body>
<main>
<article id="content">
<header>
<h1 class="title">Module <code>bftool.WordlistHandler</code></h1>
</header>
<section id="section-intro">
<details class="source">
<summary>
<span>Expand source code</span>
</summary>
<pre><code class="python">import bftool
import bftool.Types


class WordlistHandler(object):
    &#34;&#34;&#34;This class provide a high level understanding on how the arguments are prepared and then read by the
    `MainHandler`&#34;&#34;&#34;
    def __init__(self):
        self.wordlists = []
        self.__master_wordlist = None

    def __iter__(self):
        return self.__master_wordlist

    def __next__(self):
        return next(self.__master_wordlist)

    def wordlist_from_files(self, *args):
        &#34;&#34;&#34;Prepare all the wordlists from a list of file paths, understand that this function is not smart enough to
        organize them by index or by argument name like `bftool.ArgumentConstructor.Arguments` does

        Arguments:
            - args: file paths
        &#34;&#34;&#34;
        for wordlist_path in args:
            self.wordlists.append(bftool.Types.SpecialGenerator(bftool.read_file_lines, wordlist_path))

    def pure_bruteforce_setup(self, *args):
        &#34;&#34;&#34;Prepare all the wordlists from a list of bruteforce rules, understand that this function is not smart enough
        to organize them by index or by argument name like `bftool.ArgumentConstructor.Arguments` does

        Arguments:
            - args: bruteforce rules
        &#34;&#34;&#34;
        for rule in args:
            self.wordlists.append(bftool.Types.SpecialGenerator(bftool.pure_bruteforce_rule, rule))

    def wordlist_from_iterable(self, *args):
        &#34;&#34;&#34;Prepare all the wordlists from a list of iterables, understand that this function is not smart enough to
        organize them by index or by argument name like `bftool.ArgumentConstructor.Arguments` does

        Arguments:
            - args: iterables

        &#34;&#34;&#34;
        self.wordlists.extend(args)

    def setup(self):
        &#34;&#34;&#34;This function prepare the master wordlist to be  used by an iterator&#34;&#34;&#34;
        # self.__master_wordlist = bftool.custom_product(*self.__wordlists)  # At the end this never work
        self.__master_wordlist = bftool.custom_product(self.wordlists)

    def get(self):
        &#34;&#34;&#34;A friendly way to handle the iteration of the master wordlist from a while loop

        Returns:
            - The next iteration of the master wordlist
            &#34;&#34;&#34;
        try:
            return next(self.__master_wordlist)
        except StopIteration:
            return None</code></pre>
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
<dt id="bftool.WordlistHandler.WordlistHandler"><code class="flex name class">
<span>class <span class="ident">WordlistHandler</span></span>
</code></dt>
<dd>
<dd>
<div class="desc"><p>This class provide a high level understanding on how the arguments are prepared and then read by the
<code>MainHandler</code></p></div>
<details class="source">
<summary>
<span>Expand source code</span>
</summary>
<pre><code class="python">class WordlistHandler(object):
    &#34;&#34;&#34;This class provide a high level understanding on how the arguments are prepared and then read by the
    `MainHandler`&#34;&#34;&#34;
    def __init__(self):
        self.wordlists = []
        self.__master_wordlist = None

    def __iter__(self):
        return self.__master_wordlist

    def __next__(self):
        return next(self.__master_wordlist)

    def wordlist_from_files(self, *args):
        &#34;&#34;&#34;Prepare all the wordlists from a list of file paths, understand that this function is not smart enough to
        organize them by index or by argument name like `bftool.ArgumentConstructor.Arguments` does

        Arguments:
            - args: file paths
        &#34;&#34;&#34;
        for wordlist_path in args:
            self.wordlists.append(bftool.Types.SpecialGenerator(bftool.read_file_lines, wordlist_path))

    def pure_bruteforce_setup(self, *args):
        &#34;&#34;&#34;Prepare all the wordlists from a list of bruteforce rules, understand that this function is not smart enough
        to organize them by index or by argument name like `bftool.ArgumentConstructor.Arguments` does

        Arguments:
            - args: bruteforce rules
        &#34;&#34;&#34;
        for rule in args:
            self.wordlists.append(bftool.Types.SpecialGenerator(bftool.pure_bruteforce_rule, rule))

    def wordlist_from_iterable(self, *args):
        &#34;&#34;&#34;Prepare all the wordlists from a list of iterables, understand that this function is not smart enough to
        organize them by index or by argument name like `bftool.ArgumentConstructor.Arguments` does

        Arguments:
            - args: iterables

        &#34;&#34;&#34;
        self.wordlists.extend(args)

    def setup(self):
        &#34;&#34;&#34;This function prepare the master wordlist to be  used by an iterator&#34;&#34;&#34;
        # self.__master_wordlist = bftool.custom_product(*self.__wordlists)  # At the end this never work
        self.__master_wordlist = bftool.custom_product(self.wordlists)

    def get(self):
        &#34;&#34;&#34;A friendly way to handle the iteration of the master wordlist from a while loop

        Returns:
            - The next iteration of the master wordlist
            &#34;&#34;&#34;
        try:
            return next(self.__master_wordlist)
        except StopIteration:
            return None</code></pre>
</details>

***

<h3>Methods</h3>
<dl>
<dt id="bftool.WordlistHandler.WordlistHandler.get"><code class="name flex">
<span>def <span class="ident">get</span></span>(<span>self)</span>
</code></dt>
<dd>
<div class="desc"><p>A friendly way to handle the iteration of the master wordlist from a while loop</p>
<h2 id="returns">Returns</h2>
<ul>
<li>The next iteration of the master wordlist</li>
</ul></div>
<details class="source">
<summary>
<span>Expand source code</span>
</summary>
<pre><code class="python">def get(self):
    &#34;&#34;&#34;A friendly way to handle the iteration of the master wordlist from a while loop

    Returns:
        - The next iteration of the master wordlist
        &#34;&#34;&#34;
    try:
        return next(self.__master_wordlist)
    except StopIteration:
        return None</code></pre>
</details>
</dd>

***

<dt id="bftool.WordlistHandler.WordlistHandler.pure_bruteforce_setup"><code class="name flex">
<span>def <span class="ident">pure_bruteforce_setup</span></span>(<span>self, *args)</span>
</code></dt>
<dd>
<div class="desc"><p>Prepare all the wordlists from a list of bruteforce rules, understand that this function is not smart enough
to organize them by index or by argument name like <code><a title="bftool.ArgumentConstructor.Arguments" href="ArgumentConstructor#bftool.ArgumentConstructor.Arguments">Arguments</a></code> does</p>
<h2 id="arguments">Arguments</h2>
<ul>
<li>args: bruteforce rules</li>
</ul></div>
<details class="source">
<summary>
<span>Expand source code</span>
</summary>
<pre><code class="python">def pure_bruteforce_setup(self, *args):
    &#34;&#34;&#34;Prepare all the wordlists from a list of bruteforce rules, understand that this function is not smart enough
    to organize them by index or by argument name like `bftool.ArgumentConstructor.Arguments` does

    Arguments:
        - args: bruteforce rules
    &#34;&#34;&#34;
    for rule in args:
        self.wordlists.append(bftool.Types.SpecialGenerator(bftool.pure_bruteforce_rule, rule))</code></pre>
</details>
</dd>

***

<dt id="bftool.WordlistHandler.WordlistHandler.setup"><code class="name flex">
<span>def <span class="ident">setup</span></span>(<span>self)</span>
</code></dt>
<dd>
<div class="desc"><p>This function prepare the master wordlist to be
used by an iterator</p></div>
<details class="source">
<summary>
<span>Expand source code</span>
</summary>
<pre><code class="python">def setup(self):
    &#34;&#34;&#34;This function prepare the master wordlist to be  used by an iterator&#34;&#34;&#34;
    # self.__master_wordlist = bftool.custom_product(*self.__wordlists)  # At the end this never work
    self.__master_wordlist = bftool.custom_product(self.wordlists)</code></pre>
</details>
</dd>

***

<dt id="bftool.WordlistHandler.WordlistHandler.wordlist_from_files"><code class="name flex">
<span>def <span class="ident">wordlist_from_files</span></span>(<span>self, *args)</span>
</code></dt>
<dd>
<div class="desc"><p>Prepare all the wordlists from a list of file paths, understand that this function is not smart enough to
organize them by index or by argument name like <code><a title="bftool.ArgumentConstructor.Arguments" href="ArgumentConstructor#bftool.ArgumentConstructor.Arguments">Arguments</a></code> does</p>
<h2 id="arguments">Arguments</h2>
<ul>
<li>args: file paths</li>
</ul></div>
<details class="source">
<summary>
<span>Expand source code</span>
</summary>
<pre><code class="python">def wordlist_from_files(self, *args):
    &#34;&#34;&#34;Prepare all the wordlists from a list of file paths, understand that this function is not smart enough to
    organize them by index or by argument name like `bftool.ArgumentConstructor.Arguments` does

    Arguments:
        - args: file paths
    &#34;&#34;&#34;
    for wordlist_path in args:
        self.wordlists.append(bftool.Types.SpecialGenerator(bftool.read_file_lines, wordlist_path))</code></pre>
</details>
</dd>

***

<dt id="bftool.WordlistHandler.WordlistHandler.wordlist_from_iterable"><code class="name flex">
<span>def <span class="ident">wordlist_from_iterable</span></span>(<span>self, *args)</span>
</code></dt>
<dd>
<div class="desc"><p>Prepare all the wordlists from a list of iterables, understand that this function is not smart enough to
organize them by index or by argument name like <code><a title="bftool.ArgumentConstructor.Arguments" href="ArgumentConstructor#bftool.ArgumentConstructor.Arguments">Arguments</a></code> does</p>
<h2 id="arguments">Arguments</h2>
<ul>
<li>args: iterables</li>
</ul></div>
<details class="source">
<summary>
<span>Expand source code</span>
</summary>
<pre><code class="python">def wordlist_from_iterable(self, *args):
    &#34;&#34;&#34;Prepare all the wordlists from a list of iterables, understand that this function is not smart enough to
    organize them by index or by argument name like `bftool.ArgumentConstructor.Arguments` does

    Arguments:
        - args: iterables

    &#34;&#34;&#34;
    self.wordlists.extend(args)</code></pre>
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
<h4><code><a title="bftool.WordlistHandler.WordlistHandler" href="#bftool.WordlistHandler.WordlistHandler">WordlistHandler</a></code></h4>
<ul class="">
<li><code><a title="bftool.WordlistHandler.WordlistHandler.get" href="#bftool.WordlistHandler.WordlistHandler.get">get</a></code></li>
<li><code><a title="bftool.WordlistHandler.WordlistHandler.pure_bruteforce_setup" href="#bftool.WordlistHandler.WordlistHandler.pure_bruteforce_setup">pure_bruteforce_setup</a></code></li>
<li><code><a title="bftool.WordlistHandler.WordlistHandler.setup" href="#bftool.WordlistHandler.WordlistHandler.setup">setup</a></code></li>
<li><code><a title="bftool.WordlistHandler.WordlistHandler.wordlist_from_files" href="#bftool.WordlistHandler.WordlistHandler.wordlist_from_files">wordlist_from_files</a></code></li>
<li><code><a title="bftool.WordlistHandler.WordlistHandler.wordlist_from_iterable" href="#bftool.WordlistHandler.WordlistHandler.wordlist_from_iterable">wordlist_from_iterable</a></code></li>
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
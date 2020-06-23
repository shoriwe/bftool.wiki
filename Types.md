<body>
<main>
<article id="content">
<header>
<h1 class="title">Module <code>bftool.Types</code></h1>
</header>
<section id="section-intro">
<details class="source">
<summary>
<span>Expand source code</span>
</summary>
<pre><code class="python">import typing


# Low cost way to backup python generators for re-iterations
class SpecialGenerator(object):
    &#34;&#34;&#34;Low cost way to backup python generators for re-iterations, so always use it when you whant to pass generators to
    `bftool.Arguments` so the arguments distribution generator (the master one) can understand how to revert it to it&#39;s
    original state&#34;&#34;&#34;
    def __init__(self, generator_function, *args):
        &#34;&#34;&#34;
        Arguments:
            - generator_function: The function that creates the generator
            - args: the arguments to pass to that function
        &#34;&#34;&#34;
        self.function = generator_function
        self.arguments = args

    def __call__(self, *args, **kwargs):
        return self.function(*self.arguments)


# Only a Fancy way to specify how those wordlist need to be prepared
class IterableWordlists(typing.Dict):
    &#34;&#34;&#34;Structure of a Wordlist of iterables&#34;&#34;&#34;
    argument: int or str
    wordlist_iterable: typing.Iterable


class BruteforceWordlists(typing.Dict):
    &#34;&#34;&#34;Structure of a wordlist of bruteforce rules&#34;&#34;&#34;
    argument: int or str
    rule: SpecialGenerator


class FilesWordlists(typing.Dict):
    &#34;&#34;&#34;Structure of a wordlist of files&#34;&#34;&#34;
    argument: int or str
    file_path: SpecialGenerator


# Easies way to not expand arguments that are tuple
class ExpandableTuple(tuple):
    &#34;&#34;&#34;Easies way to not expand arguments that are tuple, so if you are not going to work with the internal of the
    module please leave it&#34;&#34;&#34;
    def __str__(self):
        return f&#34;ExpandableTuple({&#39;, &#39;.join(str(value) for value in self)})&#34;

    def __repr__(self):
        return f&#34;ExpandableTuple({&#39;, &#39;.join(str(value) for value in self)})&#34;</code></pre>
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
<dt id="bftool.Types.BruteforceWordlists"><code class="flex name class">
<span>class <span class="ident">BruteforceWordlists</span></span>
<span>(</span><span>...)</span>
</code></dt>
<dd>
<div class="desc"><p>Structure of a wordlist of bruteforce rules</p></div>
<details class="source">
<summary>
<span>Expand source code</span>
</summary>
<pre><code class="python">class BruteforceWordlists(typing.Dict):
    &#34;&#34;&#34;Structure of a wordlist of bruteforce rules&#34;&#34;&#34;
    argument: int or str
    rule: SpecialGenerator</code></pre>
</details>
<h3>Ancestors</h3>
<ul class="hlist">
<li>builtins.dict</li>
<li>typing.Generic</li>
</ul>
</dd>

***

<dt id="bftool.Types.ExpandableTuple"><code class="flex name class">
<span>class <span class="ident">ExpandableTuple</span></span>
<span>(</span><span>iterable=())</span>
</code></dt>
<dd>
<div class="desc"><p>Easies way to not expand arguments that are tuple, so if you are not going to work with the internal of the
module please leave it</p></div>
<details class="source">
<summary>
<span>Expand source code</span>
</summary>
<pre><code class="python">class ExpandableTuple(tuple):
    &#34;&#34;&#34;Easies way to not expand arguments that are tuple, so if you are not going to work with the internal of the
    module please leave it&#34;&#34;&#34;
    def __str__(self):
        return f&#34;ExpandableTuple({&#39;, &#39;.join(str(value) for value in self)})&#34;

    def __repr__(self):
        return f&#34;ExpandableTuple({&#39;, &#39;.join(str(value) for value in self)})&#34;</code></pre>
</details>
<h3>Ancestors</h3>
<ul class="hlist">
<li>builtins.tuple</li>
</ul>
</dd>

***

<dt id="bftool.Types.FilesWordlists"><code class="flex name class">
<span>class <span class="ident">FilesWordlists</span></span>
<span>(</span><span>...)</span>
</code></dt>
<dd>
<div class="desc"><p>Structure of a wordlist of files</p></div>
<details class="source">
<summary>
<span>Expand source code</span>
</summary>
<pre><code class="python">class FilesWordlists(typing.Dict):
    &#34;&#34;&#34;Structure of a wordlist of files&#34;&#34;&#34;
    argument: int or str
    file_path: SpecialGenerator</code></pre>
</details>
<h3>Ancestors</h3>
<ul class="hlist">
<li>builtins.dict</li>
<li>typing.Generic</li>
</ul>
</dd>

***

<dt id="bftool.Types.IterableWordlists"><code class="flex name class">
<span>class <span class="ident">IterableWordlists</span></span>
<span>(</span><span>...)</span>
</code></dt>
<dd>
<div class="desc"><p>Structure of a Wordlist of iterables</p></div>
<details class="source">
<summary>
<span>Expand source code</span>
</summary>
<pre><code class="python">class IterableWordlists(typing.Dict):
    &#34;&#34;&#34;Structure of a Wordlist of iterables&#34;&#34;&#34;
    argument: int or str
    wordlist_iterable: typing.Iterable</code></pre>
</details>
<h3>Ancestors</h3>
<ul class="hlist">
<li>builtins.dict</li>
<li>typing.Generic</li>
</ul>
</dd>

***

<dt id="bftool.Types.SpecialGenerator"><code class="flex name class">
<span>class <span class="ident">SpecialGenerator</span></span>
<span>(</span><span>generator_function, *args)</span>
</code></dt>
<dd>
<div class="desc"><p>Low cost way to backup python generators for re-iterations, so always use it when you whant to pass generators to
<code>bftool.Arguments</code> so the arguments distribution generator (the master one) can understand how to revert it to it's
original state</p>
<h2 id="arguments">Arguments</h2>
<ul>
<li>generator_function: The function that creates the generator</li>
<li>args: the arguments to pass to that function</li>
</ul></div>
<details class="source">
<summary>
<span>Expand source code</span>
</summary>
<pre><code class="python">class SpecialGenerator(object):
    &#34;&#34;&#34;Low cost way to backup python generators for re-iterations, so always use it when you whant to pass generators to
    `bftool.Arguments` so the arguments distribution generator (the master one) can understand how to revert it to it&#39;s
    original state&#34;&#34;&#34;
    def __init__(self, generator_function, *args):
        &#34;&#34;&#34;
        Arguments:
            - generator_function: The function that creates the generator
            - args: the arguments to pass to that function
        &#34;&#34;&#34;
        self.function = generator_function
        self.arguments = args

    def __call__(self, *args, **kwargs):
        return self.function(*self.arguments)</code></pre>
</details>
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
<h4><code><a title="bftool.Types.BruteforceWordlists" href="#bftool.Types.BruteforceWordlists">BruteforceWordlists</a></code></h4>
</li>
<li>
<h4><code><a title="bftool.Types.ExpandableTuple" href="#bftool.Types.ExpandableTuple">ExpandableTuple</a></code></h4>
</li>
<li>
<h4><code><a title="bftool.Types.FilesWordlists" href="#bftool.Types.FilesWordlists">FilesWordlists</a></code></h4>
</li>
<li>
<h4><code><a title="bftool.Types.IterableWordlists" href="#bftool.Types.IterableWordlists">IterableWordlists</a></code></h4>
</li>
<li>
<h4><code><a title="bftool.Types.SpecialGenerator" href="#bftool.Types.SpecialGenerator">SpecialGenerator</a></code></h4>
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
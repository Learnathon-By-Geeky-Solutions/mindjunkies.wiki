<html>
<body>
<!--StartFragment--><html><head></head><body>
<h1>🚀 Development Process</h1>
<p>Our development workflow is divided into four categories: <strong>Feature</strong>, <strong>Refactor</strong>, <strong>Fix</strong>, and <strong>Migrations</strong>.</p>
<hr>

<img src="https://github.com/user-attachments/assets/db44dc6f-bcbd-433e-8b94-c09b7fe515bc" alt="git-workflow" width="600"/>


<hr>

<h2>📦 Branch Naming Convention</h2>

Type | Branch Prefix Example
-- | --
Feature | feature/home-search
Refactor | refactor/navbar-cleanup
Fix | fix/login-bug
Migrations | migrations (only one branch)


<hr>
<h1>✨ Feature Development Process</h1>
<blockquote>
<p>Working on a new feature? Follow this!</p>
</blockquote>
<h3>1. Create a Feature Branch</h3>
<pre><code class="language-bash">git checkout develop
git pull
git checkout -b feature/&lt;feature-name&gt;
</code></pre>
<p>Example:</p>
<pre><code class="language-bash">git checkout -b feature/home-search
</code></pre>
<h3>2. Make Necessary Changes</h3>
<blockquote>
<p>Code, commit regularly, and keep your changes focused.</p>
</blockquote>
<h3>3. Add and Commit Changes</h3>
<pre><code class="language-bash">git add .
git commit -m "Add home search functionality"
</code></pre>
<h3>4. Push the Branch (If Needed)</h3>
<pre><code class="language-bash">git push -u origin feature/&lt;feature-name&gt;
</code></pre>
<h3>5. Merge Feature into Develop</h3>
<pre><code class="language-bash">git checkout develop
git pull
git merge feature/&lt;feature-name&gt;
</code></pre>
<h3>6. Final Fixes and Testing</h3>
<h3>7. Merge Develop into Main</h3>
<pre><code class="language-bash">git checkout main
git pull
git merge develop
git push
</code></pre>
<hr>
<h1>🛠️ Refactor Process</h1>
<blockquote>
<p>Improving existing code without changing its functionality? Follow this!</p>
</blockquote>
<h3>1. Create a Refactor Branch</h3>
<pre><code class="language-bash">git checkout develop
git pull
git checkout -b refactor/&lt;refactor-description&gt;
</code></pre>
<p>Example:</p>
<pre><code class="language-bash">git checkout -b refactor/navbar-cleanup
</code></pre>
<h3>2. Same Steps as Feature</h3>
<ul>
<li>
<p>Code changes</p>
</li>
<li>
<p>Add and commit</p>
</li>
<li>
<p>Push if needed</p>
</li>
<li>
<p>Merge into <code inline="">develop</code></p>
</li>
<li>
<p>Merge <code inline="">develop</code> into <code inline="">main</code></p>
</li>
</ul>
<hr>
<h1>🛡️ Fix Process</h1>
<blockquote>
<p>Fixing bugs or small issues? Use this process!</p>
</blockquote>
<h3>1. Create a Fix Branch</h3>
<pre><code class="language-bash">git checkout develop
git pull
git checkout -b fix/&lt;bug-description&gt;
</code></pre>
<p>Example:</p>
<pre><code class="language-bash">git checkout -b fix/login-bug
</code></pre>
<h3>2. Same Steps as Feature</h3>
<ul>
<li>
<p>Code changes</p>
</li>
<li>
<p>Add and commit</p>
</li>
<li>
<p>Push if needed</p>
</li>
<li>
<p>Merge into <code inline="">develop</code></p>
</li>
<li>
<p>Merge <code inline="">develop</code> into <code inline="">main</code></p>
</li>
</ul>
<hr>
<h1>🛠️ Django Migrations Workflow</h1>
<p>⚡ <strong>Important:</strong><br>
There is <strong>only one</strong> migrations branch, called simply <code inline="">migrations</code>.</p>
<h3>Migrations Workflow</h3>
<h3>1. Before Changing Models</h3>
<p>Switch to the <code inline="">migrations</code> branch:</p>
<pre><code class="language-bash">git checkout migrations
git pull
</code></pre>
<h3>2. Make Model Changes &amp; Create Migrations</h3>
<p>Edit your Django models and then run:</p>
<pre><code class="language-bash">python manage.py makemigrations
</code></pre>
<h3>3. Add and Commit Migration Changes</h3>
<pre><code class="language-bash">git add .
git commit -m "Add migrations for &lt;describe-change&gt;"
</code></pre>
<h3>4. Push Migrations Branch</h3>
<pre><code class="language-bash">git push
</code></pre>
<h3>5. Merge Migrations into Your Feature Branch</h3>
<p>Switch back to your feature branch and merge:</p>
<pre><code class="language-bash">git checkout feature/&lt;feature-name&gt;
git merge migrations
</code></pre>
<h3>6. Continue Normal Workflow</h3>
<ul>
<li>
<p>Merge your feature into <code inline="">develop</code></p>
</li>
<li>
<p>Merge <code inline="">develop</code> into <code inline="">main</code></p>
</li>
</ul>
<blockquote>
<p><strong>⚠️ Always notify teammates before touching the <code inline="">migrations</code> branch!</strong></p>
</blockquote>
<hr>
<h1>✅ Quick Checklist</h1>
<ul class="contains-task-list">
<li class="task-list-item">
<p><input type="checkbox" checked="" disabled=""> Create a branch from <strong>develop</strong></p>
</li>
<li class="task-list-item">
<p><input type="checkbox" checked="" disabled=""> Use correct naming (<code inline="">feature/</code>, <code inline="">refactor/</code>, <code inline="">fix/</code>)</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" checked="" disabled=""> Use <strong>only</strong> <code inline="">migrations</code> branch for model changes</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" checked="" disabled=""> Push branches if needed</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" checked="" disabled=""> Merge in order: <strong>feature → develop → main</strong></p>
</li>
</ul>
<hr>
</body>
</html>
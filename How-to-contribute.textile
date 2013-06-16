This document provides information on how to contribute to karyon.

h2. Report an issue

You can report bugs/suggestions using the following URL

https://github.com/Netflix/karyon/issues

h2. Fork and get the source

You should first fork the karyon project to your own account 

h2. Build

Karyon uses Gradle for build.

Once you have cloned the repo and checked out the master branch, you can use the following command to build from your working directory:

<pre><code>
./gradlew clean build
</code></pre>

The following directory contains built artifacts and different reports/test results.

<pre><code>
karyon-<subproject>/build
</code></pre>
<h1> Selecting the best VCS </h1>
<h2> What is a Version Control System?
<p> Before exploring which Version Control System is best, we should first establish what a Version Control System is. Version control software, also known as revision control or source control systems, is used to track changes to software development projects, and allow team members to change and collaborate on the same files. Version control software allows developers to work simultaneously on code and isolate their own work through branches.

<h2>Which VCS is the best choice?</h2>
<p>The best VCS is entirely dependent on the project and the preferences of the user. </p>

<h2> Overview of Some of the Most Popular VCS</h2>
<p> In order to select the best VCS for a project, it's important to understand the advantages and disadvantages of each.</p>
 
<h4>Git</h4> <img align="right" width="150" height="51" src="https://git-scm.com/images/logos/1color-orange-lightbg@2x.png">
<p>Git is an open-source and widely used distributed version control system. Initially created by Linus Torvalds to manage the development of the Linux kernel, it has over time become one of the software industry’s most popular version control systems. Git provides tools for committing changes, branching, and merging code. Git branches are fast and easy to merge while collaborating with other developers, as well as creating and managing repositories of their source code. With its distributed model, developers can work independently on code and merge their changes later.</p>
<p>Pros</p>
<ul>
<li>Widely used and well-supported</li>
<li>Distributed model allows for easy collaboration</li>
<li>Easy branching and merging</li>
</ul>
<p>Cons</p>
<ul>
<li>Steeper learning curve for beginners</li>
<li>Limited GUI options</li>
</ul>
<p><b>Why use Git?</b>Use Git when you need numerous contributors to work in parallel, where you expect lots of potential merge conflicts, and when you need contributors to be able to work locally offline. Because it handles merge conflicts, Git makes sense for most open-source projects, where contributors often work without external coordination. Git shines in a wide range of environments with complex codebases and distributed teams.</p>

<h4>SVN (Apache Subversion)</h4> <img align="right" width="111" height="75" src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQQq-KvNlF4Z5QCry1WFHIzLEytjiTJ9AEKUQ&usqp=CAU">
<p align="left">Apache Subversion (commonly referred to as SVN) was developed by the Apache Software Foundation. SVN is a centralized version control system that allows developers to manage changes to their software projects over time. It is distributed under the Apache License, an open-source license allowing users to use, modify and distribute the software freely. Subversion helps developers to manage their source code, documentation, and other digital assets. It enables multiple developers to collaborate on the same codebase simultaneously and provides a centralized repository for storing all code versions. This makes it easier to manage changes, collaborate with others, and maintain a clear history of all modifications made to the code.</p>

<p>Pros</p>
<ul>
<li>Centralized model simplifies administration</li>
<li>Mature and stable</li>
<li>Excellent GUI options</li>
</ul>
<p>Cons</p>
<ul>
<li>Centralized model can limit collaboration, and potentially create a single point of failure for a project</li>
<li>Slower performance with large repositories</li>
</ul>
<p><b>Why use SVN?</b> Use SVN when you need a VCS that favors top-down management, easy contributions, and does not require you to work entirely offline. SVN often comes out on top for enterprise usage specifically for its granular access control, and it is the clear choice if you need to set up security hierarchies. </p>




<h4>Mercurial</h4>
<img align="right" width="142" height="88" src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRsAwTtQ_xa8zOb1rGca6tVVyLiA8_ZE6ST0Q&usqp=CAU">
<p align="left">Matt Mackall, the creator of Mercurial, announced the project on April 19, 2005, in response to the announcement by Bitmover that they were withdrawing the free version of BitKeeper. The Linux kernel project had used BitKeeper for version control, and the loss of the free version prompted Mackall to create a replacement system. Mercurial was developed as a distributed version control system and is written in Python with similar aims to Git, initiated by Linus Torvalds just a few days earlier. Both Git and Mercurial have since become popular choices for version control in software development projects. Mercurial distributed nature allows for more flexibility and robustness in collaborative development. Every developer has a complete copy of their code repository, including the entire history of changes. The advanced branching and merging capabilities make it easier for developers to manage changes and work on multiple project versions simultaneously. The integrated web interface also simplifies the process of accessing and sharing project data.</p>
<p>Pros</p>
<ul>
<li>Easy to learn and use</li>
<li>Efficient handling of large projects</li>
<li>Extensible with plugins</li>
</ul>
<p>Cons</p>
<ul>
<li>Less popular than Git</li>
<li>Limited third-party integrations</li>
</ul>
<p><b>Why use Mercurial?</b> While Mercurial is a Distributed VCS like Git, it has many strengths that may make it a better choice for some projects. Mercurial's big advantage is that it’s easy to learn and use, which is useful for less-technical content contributors. The syntax is simpler, and the documentation is easier to understand. Furthermore, it works the way a tool should — you don’t think about it while using it. Mercurial is safer for less experienced users because it doesn’t allow you to change history. You can only change your last commit with “hg commit – amend”
 </p>


<h3> Sources</h3>

[Atlassian](https://www.atlassian.com/git/tutorials/why-git#:~:text=In%20addition%2C%20Git%20is%20very,your%20own%20open%20source%20code.)

[G2](https://www.g2.com/categories/version-control-software)

[Linode](https://www.linode.com/docs/guides/svn-vs-git/)

[Perforce](https://www.perforce.com/blog/vcs/mercurial-vs-git-how-are-they-different#:~:text=Git%20Is%20More%20Complex%2C%20With%20More%20Commands&text=Its%20documentation%20is%20also%20harder,intuitive%20GUI%20to%20accompany%20it.)

[Sitepoint](https://www.sitepoint.com/best-free-version-control-software)

[Stack Overflow](https://stackoverflow.blog/2023/01/09/beyond-git-the-other-version-control-systems-developers-use/)


<hr>

[Table of Contents](https://github.com/askootsky/IT115-Wiki/wiki/Table-Of-Contents)

[Home](https://github.com/askootsky/IT115-Wiki/wiki)
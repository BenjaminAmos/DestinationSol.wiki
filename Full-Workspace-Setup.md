Full Workspace Setup
====================

The Destination Sol engine (and for the time being, module) repository at https://github.com/MovingBlocks/DestinationSol is the heart and central workspace of mostly everything Destination Sol.

To set up the workspace is a fairly easy process:

* Git clone or download a source zip from GitHub to some location on your computer
  * See GitHub or Google for various Git tutorials. In short you'd clone with ``git clone https://github.com/MovingBlocks/DestinationSol.git`` into a local workspace directory
* Run ``gradlew`` once in the root of the chosen directory via command prompt / terminal

.. note::

  In OSX or Linux, the command is ``./gradlew`` instand of ``gradlew``

That's it, really! You now should have a functioning game workspace.

Requirements
------------

Okay, you might want a little more than that. The only mandatory requirement is a Java 8 SDK which you either download from `Oracle <http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html>`_ or get via `OpenJDK <http://openjdk.java.net>`_.

.. note::

  Using OpenJDK has a slightly higher risk for encountering :ref:`Common Issues <common_issues>` - for instance the `Launcher <https://github.com/MovingBlocks/TerasologyLauncher>`_ requires JavaFX which isn't always bundled with OpenJDK.

Beyond that you might want an IDE and some IDE plugins, see :ref:`Setup in IntelliJ <ide_intellij>` or :ref:`Setup in Eclipse <ide_eclipse>`. Maybe even a tool like `YourKit <https://www.yourkit.com>`_ to help profile game performance. But everything else really is optional!

Most our automation and project setup happens through `Gradle <http://gradle.org>`_ which the ``gradlew`` script downloads a version of if needed. The initial ``gradlew`` execution will download all project dependencies (Maven style - downloading half the internet). Just give it a while. Read more on :ref:`Codebase Structure <codebase_structure>` if interested.


Run game from source
--------------------

As long as you have the code and Java 8 you can run the game from source simply with ``gradlew game``

Any problem encountered at this point is usually from Java not being configured right, such as having an older version as your default Java. See :ref:`Common Issues <common_issues>` for more.

.. note::

  Ask in the `Destination Sol Forum <http://forum.terasology.org/forum/destination-sol.57/>`_ if issues remain, or come join us on ``#terasology`` on Freenode IRC. See :ref:`Using IRC <using_irc>` and please be patient :-) IRC isn't necessarily instant communication and it may take a while to get a reply.

.. _ide_intellij:

IntelliJ
--------

Running from command line is good and fine and some enjoy simply working in a plain text editor. For those preferring a full integrated development environment (IDE) we recommend `IntelliJ <https://www.jetbrains.com/idea/download>`_

We have a series of customizations that prepare run configurations, Git integration, and so on for the project, specifically for IntelliJ. Eclipse has fewer of these but is still entirely usable, as is NetBeans, but you'll need to figure out some details there yourself.

To prepare project files for IntelliJ simply run ``gradlew idea`` which as any ``gradlew`` also does the initial dependency fetch so you can go straight from source download to ``gradlew idea`` you don't need a separate plain ``gradlew`` step.

Open the resulting ``DestinationSol.ipr`` as an existing project in IntelliJ

.. warning ::

  Do **not** create a new project or attempt to import the project via Gradle. It is possible to get that working but it may miss customizations and cause confusion.

.. warning ::
  After openning ``DestinationSol.ipr``, IntelliJ will show: **Unlinked Gradle project?** **Don't** click on **Import Gradle project**


The opened project should leave you with a series of run configurations to execute the game (and server) in various formats. It'll hook up our license header as a template, configure code analytics, and so on.

|

Git
---

Git will be enabled as source control, however going deeper into the details of using Git is outside the scope of this wiki. Please `see the excellent resources on GitHub for more <https://help.github.com/articles/good-resources-for-learning-git-and-github>`_ like their `bootcamp <https://help.github.com/categories/bootcamp>`_ series.


.. seealso::

  * :ref:`Contributing <contributing>` - understand how to work on the GitHub (fork code repositories on GitHub,interact with several at once, etc).
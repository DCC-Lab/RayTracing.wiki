Welcome to the RayTracing Tutorial Project
==========================================

* Before anything, read the project [README](https://github.com/DCC-Lab/RayTracing/) to get started and understand what this Python module is all about and what ray tracing is.
* The list of things to do (called *Issues*) are [here](https://github.com/DCC-Lab/RayTracing/issues). If they are not assigned to anyone, you can take them by assigning them to you.
* The KanBan board tracking everything To Do/In Progress/Done is [here](https://github.com/DCC-Lab/RayTracing/projects/1). Things move along from left to right.  Things to do can be issues or other things not on GitHub

1. To get started on writing, read [HOWTO modify the article file](https://github.com/DCC-Lab/RayTracing/wiki/HOWTO-modify-article.md). The article is on [Overleaf](https://www.overleaf.com/6413942255zhhcsmztrbsp)
   1. Start by discussing with Daniel a section you want to work on
   2. Propose a quick outline
   3. Keep your iterations short: it is frustrating for you if you must rewrite or delete large sections
   4. Sometimes, finding the right word for a sentence can take 30 minutes.  That is normal.
2. To get started on coding, read [HOWTO-Code on GitHub](https://github.com/dccote/Enseignement/blob/master/HOWTO/HOWTO-GitHub.md).
   1. You can adopt any issue, as long as you own it properly: go through, fix it, call for help if needed.
   2. Always create a branch to work.  Start from *master* or a sub-branch if you are working on a specific detail that has not been merged yet into master.
   3. Very now and then, `Fetch` in the GitHub application to get changes to get your branch up to date
   4. Every day, click `Update from Master` in the GitHub application to pull important changes that were accepted major changes  
   5. Readability of the code is essential: docstring for each function, proper capitalization. Read [HOWTO Coding Style Guide](https://github.com/DCC-Lab/Documentation/blob/master/HOWTO/HOWTO-CodingStyle.md)
   6. For proper testing, you must run from the `Raytracing` directory, so that when you call "import raytracing", it takes your own local copy, not another copy elsewhere on your computer.
   7. Any changes where you fix a given function that does not work properly will probably be accepted quickly.
   8. Any changes where you propose a new algorithm will be reviewed carefully. Remember, speed is not the key design goal: readability and usability are.
   9. **Any changes to the API (i.e. if you change a function name or the number of arguments) without backward compatibility is not accepted unless you provide strong (and good) arguments**. We do no program only for us: people have been using the code for some time now.
   10. Proper capitalization is important. Function and variable names are very important.
   11. Create a Pull request when done.  Assign reviewers: D. Côté + others if you want feedback from others.
   12. Only D. Côté can merge the pull requests.
   13. Upon review and merge, the branch will be deleted on the server.
   14. If the branch is deleted on the server, your copy of the branch on your computer will appear as "Publish to GitHub" in the GitHub Desktop application.  You must delete it.

3. To get started on writing tests, read [HOWTO Write Unit Tests](https://github.com/DCC-Lab/RayTracing/wiki/HOWTO-write-Unit-Tests)
   1. We aim for 90% coverage with the tests.
   2.  You find a bug? Create a test that illustrates it, then create an Issue.  Then go to 2.

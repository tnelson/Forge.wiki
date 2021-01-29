To run Forge, you will need to have DrRacket version 7.9.  or greater. You can download it [here](https://download.racket-lang.org/all-versions.html); make sure you pick 7.9, even after 7.10 is released.

To install Forge from DrRacket, you can go to _File > Install Package_. Type _forge_ as the package name and choose **Install** (if it's already installed, it'll be an **Update** button, which it's good to do regularly as we will be pushing new features/content throughout the semester). Alternatively, from the command line, run
```bash
raco pkg install forge
```

Note that you will also need [Java 8](https://www.oracle.com/java/technologies/javase-downloads.html) or greater to run Forge.

Once Racket, Forge, and Java are installed, you should confirm that everything is working properly. Open DrRacket, which is Racket's standard IDE. Paste in a single line _#lang forge_ and click **Run**. After a few seconds, you should see a prompt _>_ appear in the lower window. Congratulations, Forge should now be installed!
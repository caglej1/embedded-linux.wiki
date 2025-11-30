# Welcome to the embedded-linux wiki!

I am compiling what I learn about Embedded Linux here.

## Note to self

To be able to commit from the command line in Linux to this repo, I followed the steps to set up an SSH key outlined here:  
**https://docs.github.com/en/authentication/connecting-to-github-with-ssh/about-ssh**

After completing those steps to configure the SSH key, I had to enter this git command (substituting <> options with actual values) for `git push origin main` to work:

```git remote set-url origin git@github.com:<user>/<project>.git```
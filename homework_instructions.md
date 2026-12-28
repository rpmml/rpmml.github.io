---
layout: home
title: Problem Sets
nav_order: 2.6
---

# Problem Sets

---

## One-Time Setup

### ASAP: Complete Course Registration Form

If you have not done so already, [complete the course registration form](https://forms.gle/JTqrUAYcUb4tp1hv7). You will need to complete this form and wait up to 24 hours to get access to the problem set code.

### Enroll in Gradescope

If you are not already enrolled in the Spring 2027 course on [Gradescope](https://www.gradescope.com/), use the access code provided by the course staff. See [here](https://guides.gradescope.com/hc/en-us/articles/21853290544909-Joining-a-Course) for detailed instructions.

### Fork the Course Code

After you get access to [the course code](https://github.com/rpmml/rpmml-code), you should [fork](https://docs.github.com/en/pull-requests/how-tos/work-with-forks/fork-a-repo) it. You will write and submit problem set code through your fork.

![GitHub fork illustration](/assets/images/github-fork-illustration.png)

### Clone Your Fork

Follow the [instructions on GitHub](https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository) to clone your forked repository. Make sure that you clone your fork and not the original ("upstream") repository.

### Set Upstream

The following commands assume that you have [set up SSH for GitHub](https://docs.github.com/en/authentication/connecting-to-github-with-ssh). Run them from your cloned repository.

```bash
git remote add upstream git@github.com:rpmml/rpmml-code.git
git fetch upstream
```

This will allow you to pull in future updates to the course code.

### Install the Code

We require that you use a virtual environment when working with course code to avoid unintended interactions with other code on your machine. Specifically, we require you to use [uv](https://docs.astral.sh/uv/getting-started/installation/). Follow the instructions to install uv if you do not already have it.

**Make sure that you fully deactivate any conda environments before running these steps.**

To install the code and test the installation, run the following command from your cloned repository.

```bash
./run_ci_checks.sh
```

This script uses uv to set up a Python 3.12 virtual environment in `.venv` and runs the course code checks. The tests for the problem sets are separate.

## Working on Problem Sets

### Download the PDF

Problem set PDFs will be posted on the [course calendar](/calendar/).

### Complete Written Exercises

LaTeX is preferred, but immaculately hand-written answers are also allowed.

### Complete Coding Exercises

Here is how to work on Problem Set 1. For subsequent problem sets, use the directory and filenames given in the handout.

1. Pull upstream changes with `git pull --no-rebase upstream main`.
2. Complete the missing code in `assignments/pset1/comparing_search.py` and `assignments/pset1/custom_pddl.py`.
3. Test your answers with `uv run pytest assignments/pset1`. To test just the first exercise, run `uv run pytest assignments/pset1/test_comparing_search.py`. You should expect the tests to fail until you complete the missing code.
4. Save, commit and push your code throughout the assignment.

```bash
git add -u
git commit -m "Work on Problem Set 1"
git push origin HEAD
```

## Submitting Problem Sets

You will submit both written and coding exercises through Gradescope. There will be two separate submissions for written answers and for code. The code will be autograded and in most cases will not be manually reviewed by instructors. (Note that there are automated plagiarism checks.) You can resubmit as many times as you want.

### Submitting Written Answers

Submit your written answers in one PDF on Gradescope.

### Submitting Code

Submit your code on Gradescope using the GitHub plugin, as shown below. Select your fork and the branch that you pushed to (usually `main`), then click **Upload**.

![GitHub Gradescope illustration](/assets/images/github-gradescope.png)

When the autograder finishes, check that you see a score and the results for each test. The autograder should simply run the tests that you have locally. There are no additional hidden tests. If there is a discrepancy between the local tests and Gradescope, that either means that your code is nondeterministic, or our code has an issue. Consider the first possibility and then reach out if you continue to see a discrepancy.

## Troubleshooting

If you run into any technical trouble, please don't hesitate to ask on [Ed](https://edstem.org/us/courses/109619/discussion). If your question includes your code or written answers, make a private post to the course staff.

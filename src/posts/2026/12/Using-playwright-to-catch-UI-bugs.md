---
title: "Using playwright to catch UI bugs"
date: "2026-12-28"
tags:
- playwright
- CI/CD
---

Recently I was upgrading dependencies<!-- excerpt --> on my [11ty blog template](https://github.com/kohrongying/11ty-blog-starter) and found a UI regression (weird hyphen behavior). Didn't know how long it was around for, or which exact package caused it. 

After pushing out the fix, I got to adding some visual regression testing. Tldr; it is now a visual regression workflow [github action](https://github.com/kohrongying/11ty-blog-starter/actions/workflows/visual.yml) that runs on pull requests that open to merge to my main branch.

I've heard of web automation tools like [Playwright](https://playwright.dev/) and Selenium, but this was my first time utilising it. The set up was pleasantly easy and fuss-free.

## Setting up the workflow

1. Install dependencies
    - playwright - the automation, chromium - the browser used for end to end testing
2. Set up playwright config 
    - how to run your app end to end; AI wrote this hehe
3. Set up playwright tests (AI wrote this too hehe)
4. In my case, set up the one time snapshots 
    - Baseline images to compare diffs, ie. the before pics
    - Make sure to commit them into your source control
5. Set up CI/CD for visual regression testing
    - Github action runs it on every pull request to main
    - Workflow runs playwright tests and creates the after pics and diffs against the baseline
    - Any diffs results in a failed test
    - Add rulesets to disable force push to main to ensure no change causes any UI regression 
    - Playwright reports are downloadable as artifacts to the workflow

It is rather simple and surprised it took me this long to set it up. 

## Simple Demo 
An example of a [demo PR](https://github.com/kohrongying/11ty-blog-starter/pull/38) I opened with a regression error. The image below shows the diff that I got from the report (its literally two hyphens, you gotta squint)

{% asset_img 'visual-1-diff.png' 'playwright_demo' %}

## Bye bye 2026
Okay short post to close out the year. I appreciate the velocity I got with setting visual regression tests on the CI/CD workflow, and not afraid to say I still have so much to learn.

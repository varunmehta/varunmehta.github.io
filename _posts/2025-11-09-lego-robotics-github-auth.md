---
title: "SpikePrimeGit - Chrome and GitHub plugin"
layout: post
date: 2025-11-09
image: https://varunmehta.github.io/spike-prime-git/images/icon128.png
headerImage: true
tag:
- robotics
- FLL
- github
- authentication
- projects
- lego
- technical
- architecture
star: false
hidden: false
projects: true
category: blog
author: varunmehta
description: Using GitHub to store python and block code from spike prime
---

> **UPDATE**: *The Chrome plugin is now available on the web store!*

[![Available in the Chrome Web Store](https://developer.chrome.com/static/docs/webstore/branding/image/iNEddTyWiMfLSwFD6qGq.png)](https://chromewebstore.google.com/detail/spikeprimegit/ldiklhfinipoikhmfbnamjklkigcppoe)

I joined the Facebook group [**FLL Challenge: Share and Learn**](https://www.facebook.com/share/g/1F88RjiSYk/?mibextid=wwXIfr), and it's a helpful resource for new coaches. Another site, [FLLTutorials](https://flltutorials.com/), also has a lot of guides to help new coaches navigate the program with their teams.

After spending more than 2 weeks with the kids, coaching them on how different sensors and motors work, and trying to explain `f = ma` and `d = vt`, along with the `circumference` of a circle and the distance traveled by a wheel, they were finally down to building their first bot and writing some code. After every class, the team was religiously uploading the `llsp3` file to GitHub.

One common theme I saw being posted regularly on the Facebook group was frustration over lost code, from accidentally not downloading the file or not saving it after they started coding. The code was lost due to a system/browser crash, and they had no way to go back to an older version. The most common recommended solution is to use Google Drive or OneDrive to store the `llsp3` file. Download the code and rename the file with the day's date stamp.

# Enter SpikePrimeGit

[SpikePrimeGit](https://varunmehta.github.io/spike-prime-git/) is a Chrome extension that helps students and coaches automatically save LEGO SPIKE Prime projects to GitHub. This makes it easy to:

* Version Control: Keep track of changes to your projects over time
* Backup: Never lose your hard work - everything is safely stored in the cloud
* Collaboration: Share projects with teammates and coaches
* Portfolio: Build a portfolio of your robotics projects

For a long, long time, developers have been using some type of version control system to work on the same code base, allowing them to collaborate with other developers and also giving them the freedom to go back to an older version in case of a mistake. The current flavour of the month for version control is `git`, and GitHub is the best free cloud service to host repositories.

I spent some time learning how to write a Chrome plugin. [Claude Code](https://www.claude.com/product/claude-code) did make the process a lot faster and easier to work with. There are 2 parts to the plugin: a GitHub Marketplace App and a Chrome Web Store plugin, both of which are under review and can take from 3 days to 6 weeks, depending upon the level of scrutiny required.

If you are a skilled developer, you can sideload the plugin and test it. Check out the [documentation](https://varunmehta.github.io/spike-prime-git/) and please provide any [feedback](https://github.com/varunmehta/spike-prime-git/issues).


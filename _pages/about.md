---
permalink: /
title: "About me"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

Hello 👋 I'm Hobin, a second-year Ph.D. student at CMU, where I'm fortunate to be co-advised by Professor [Lujo Bauer](https://users.ece.cmu.edu/~lbauer/) and Professor [Nicolas Christin](https://www.andrew.cmu.edu/user/nicolasc/).

My research focuses on how to evaluate AI behavior in security and privacy contexts. I have been analyzing LLM responses, and I am becoming increasingly interested in the behavior of AI agents. By understanding and evaluating AI, I hope to contribute to its safe and responsible use and development.

Before starting my Ph.D., I was working on network security under the supervision of Professor [Min Suk Kang](https://netsp.kaist.ac.kr/min-suk-kang) at KAIST.

For anyone who wants to talk about research or any random topic, feel free to reach out 🙌

<h1>NEWS</h1>
<div style="
  max-height: 190px;
  overflow-y: auto;
  border: 1px solid var(--global-border-color);
  border-radius: 8px;
  padding: 8px 12px;
  background-color: var(--global-footer-bg-color);
  color: var(--global-text-color);
  scroll-behavior: smooth;
">
  <table style="border-collapse: collapse; border: none; font-size: 16px; width: 100%; color: inherit; table-layout: fixed;">
    <colgroup>
      <col style="width: 120px;">
      <col>
    </colgroup>
    <tr>
      <td style="padding: 4px 12px; border: none; white-space: nowrap; vertical-align: top;"><strong>Aug. 2026</strong></td>
      <td style="padding: 4px 0; border: none; vertical-align: top;">🎉 My first Ph.D. paper about understanding users' security and privacy questions to LLMs was accepted to EMNLP 2026.</td>
    </tr>
    <tr>
      <td style="padding: 4px 12px; border: none; white-space: nowrap; vertical-align: top;"><strong>Aug. 2025</strong></td>
      <td style="padding: 4px 0; border: none; vertical-align: top;">🥳 I’m excited to begin my Ph.D. journey. Stay tuned for what’s next!</td>
    </tr>
    <tr>
      <td style="padding: 4px 12px; border: none; white-space: nowrap; vertical-align: top;"><strong>Feb. 2025</strong></td>
      <td style="padding: 4px 0; border: none; vertical-align: top;">🎓 I earned my Master’s degree from KAIST.</td>
    </tr>
    <tr>
      <td style="padding: 4px 12px; border: none; white-space: nowrap; vertical-align: top;"><strong>Feb. 2025</strong></td>
      <td style="padding: 4px 0; border: none; vertical-align: top;">🎉 My first authored paper on usable security and privacy was accepted to PETS 2025.</td>
    </tr>
    <tr>
      <td style="padding: 4px 12px; border: none; white-space: nowrap; vertical-align: top;"><strong>Jan. 2025</strong></td>
      <td style="padding: 4px 0; border: none; vertical-align: top;">🎉 Paper on network security was accepted to USENIX Security 2025.</td>
    </tr>
  </table>

</div>
<br>

Publications
======
### 2026

<ul>
  <li>
    <strong> Security and Privacy Prompts in the Wild: What Users Ask LLMs and How LLMs Respond </strong><br>
    <b><u>Hobin Kim</u></b>*, Xiaoyuan Wu*, Omer Akgul, Lujo Bauer, Nicolas Christin (*Equal contribution)<br>
    In EMNLP'26 (Oral Presentation)<br>
    <a href="https://aclanthology.org/2026.emnlp-main.2571/">[paper]</a> <a href="https://aclanthology.org/2026.emnlp-main.2571.mp4">[oral presentation]</a>
  </li>
</ul>

### 2025

<ul>
  <li>
    <strong> Onions Got Puzzled: On the Challenges of Mitigating {Denial-of-Service} Problems in Tor Onion Services </strong><br>
    Jinseo Lee, <b><u>Hobin Kim</u></b>, Min Suk Kang <br>
    In USENIX Security'25 (Honorable Mention)<br>
    <a href="https://www.usenix.org/conference/usenixsecurity25/presentation/lee">[paper]</a>
  </li>
  <li>
    <strong> Understanding User Privacy Perceptions in Video Conferencing: Insights from a Feature-Specific User Study </strong><br>
    <b><u>Hobin Kim</u></b>, Wonho Song, Joseph Seering, Min Suk Kang <br>
    In PETS'25<br>
    <a href="https://petsymposium.org/popets/2025/popets-2025-0096.php">[paper]</a>
  </li>
</ul>

<!-- Getting started
======
1. Register a GitHub account if you don't have one and confirm your e-mail (required!)
1. Fork [this template](https://github.com/academicpages/academicpages.github.io) by clicking the "Use this template" button in the top right. 
1. Go to the repository's settings (rightmost item in the tabs that start with "Code", should be below "Unwatch"). Rename the repository "[your GitHub username].github.io", which will also be your website's URL.
1. Set site-wide configuration and create content & metadata (see below -- also see [this set of diffs](http://archive.is/3TPas) showing what files were changed to set up [an example site](https://getorg-testacct.github.io) for a user with the username "getorg-testacct")
1. Upload any files (like PDFs, .zip files, etc.) to the files/ directory. They will appear at https://[your GitHub username].github.io/files/example.pdf.  
1. Check status by going to the repository settings, in the "GitHub pages" section

Site-wide configuration
------
The main configuration file for the site is in the base directory in [_config.yml](https://github.com/academicpages/academicpages.github.io/blob/master/_config.yml), which defines the content in the sidebars and other site-wide features. You will need to replace the default variables with ones about yourself and your site's github repository. The configuration file for the top menu is in [_data/navigation.yml](https://github.com/academicpages/academicpages.github.io/blob/master/_data/navigation.yml). For example, if you don't have a portfolio or blog posts, you can remove those items from that navigation.yml file to remove them from the header. 

Create content & metadata
------
For site content, there is one Markdown file for each type of content, which are stored in directories like _publications, _talks, _posts, _teaching, or _pages. For example, each talk is a Markdown file in the [_talks directory](https://github.com/academicpages/academicpages.github.io/tree/master/_talks). At the top of each Markdown file is structured data in YAML about the talk, which the theme will parse to do lots of cool stuff. The same structured data about a talk is used to generate the list of talks on the [Talks page](https://academicpages.github.io/talks), each [individual page](https://academicpages.github.io/talks/2012-03-01-talk-1) for specific talks, the talks section for the [CV page](https://academicpages.github.io/cv), and the [map of places you've given a talk](https://academicpages.github.io/talkmap.html) (if you run this [python file](https://github.com/academicpages/academicpages.github.io/blob/master/talkmap.py) or [Jupyter notebook](https://github.com/academicpages/academicpages.github.io/blob/master/talkmap.ipynb), which creates the HTML for the map based on the contents of the _talks directory).

**Markdown generator**

The repository includes [a set of Jupyter notebooks](https://github.com/academicpages/academicpages.github.io/tree/master/markdown_generator
) that converts a CSV containing structured data about talks or presentations into individual Markdown files that will be properly formatted for the Academic Pages template. The sample CSVs in that directory are the ones I used to create my own personal website at stuartgeiger.com. My usual workflow is that I keep a spreadsheet of my publications and talks, then run the code in these notebooks to generate the Markdown files, then commit and push them to the GitHub repository.

How to edit your site's GitHub repository
------
Many people use a git client to create files on their local computer and then push them to GitHub's servers. If you are not familiar with git, you can directly edit these configuration and Markdown files directly in the github.com interface. Navigate to a file (like [this one](https://github.com/academicpages/academicpages.github.io/blob/master/_talks/2012-03-01-talk-1.md) and click the pencil icon in the top right of the content preview (to the right of the "Raw | Blame | History" buttons). You can delete a file by clicking the trashcan icon to the right of the pencil icon. You can also create new files or upload files by navigating to a directory and clicking the "Create new file" or "Upload files" buttons. 

Example: editing a Markdown file for a talk
![Editing a Markdown file for a talk](/images/editing-talk.png)

For more info
------
More info about configuring Academic Pages can be found in [the guide](https://academicpages.github.io/markdown/), the [growing wiki](https://github.com/academicpages/academicpages.github.io/wiki), and you can always [ask a question on GitHub](https://github.com/academicpages/academicpages.github.io/discussions). The [guides for the Minimal Mistakes theme](https://mmistakes.github.io/minimal-mistakes/docs/configuration/) (which this theme was forked from) might also be helpful. -->

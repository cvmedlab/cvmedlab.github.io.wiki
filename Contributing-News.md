# Contributing News Items

## Overview

Welcome to the News Contributions guide! Our lab website’s news section is built with Quarto, and we want to make it easy for everyone to share updates. This page explains how you can create a news item, submit your changes via a pull request, and have your news featured on the website.

## Prerequisites

- A GitHub account.
- Basic familiarity with GitHub’s interface (e.g., editing files, committing changes, and submitting pull requests). See [Github Skills](https://skills.github.com/) for some introductory learning.
- (Optional) The Github Desktop app (Mac) or a local Git installation if you prefer to work from your computer. Otherwise, you can use GitHub’s online editor.

## Step-by-Step Instructions

### 1. Fork or Create a Branch

- **Using the GitHub Web Interface:**
  1. Navigate to [cvmedlab.github.io](https://github.com/cvmedlab/cvmedlab.github.io/).
  2. If you don’t have push access, click the **Fork** button in the upper-right corner to create your own copy.
  3. Alternatively, you can request collaborator access from Dr. Smith and once you have it, create a new branch (e.g., `news-update-YYYYMMDD`) from the main branch.

### 2. Locate the News Section

- The news items are stored in the dedicated news folder (`news/`).
- If you're adding a brand new news item, you'll want to add your update in `news/posts/`.  
- Otherwise, if you’re unsure where to add your update, please check the [Project Structure](#) page or ask the website maintainer.
- **Before you Start:** Check out other similar news items for examples of how we've done these before. One of these should get you 80% (or more) of the way to a completed set of files for the new news post. 

### 3. Create a New News Item

- **File Naming:**
  - Create a new Quarto file (with the extension `.qmd`).
  - We recommend naming your file with the date and a short title, for example:
    ```
    2025-03-25-new-data.qmd
    ```

- **File Content:**
  - Start with a YAML header. For example:
    ```yaml
    ---
    title: "New Data Arrival"
    date: "2025-03-25"
    author: "Your Name"
    categories: [News, Lab Update]
    ---
    ```
  - Then add your news content below the header. Use Markdown to format text, lists, links, and images. Here’s a simple example:
    ```markdown
    We are excited to announce the arrival of new data in our lab!
    
    **Highlights:**
    - 4 new years of data
    - linked death registry
    
    For more details, check out the [data dictionary](https://example.com/specs).
    ```

### 4. Commit Your Changes

- **Using the GitHub Web Interface:**
  1. Click the “Edit” button on the file view (or use the “Add file” > “Create new file” option).
  2. Paste your content, then scroll down to the commit section.
  3. Write a brief commit message (e.g., “Add news item for new equipment arrival”).
  4. Commit your change to your branch or fork.
  
- **If You’re Working Locally:**
  1. Save your file in the appropriate folder.
  2. Stage and commit your changes using Git.
  3. Push your branch to GitHub.

### 5. Submit a Pull Request

- Once your changes are pushed:
  1. Navigate to the repository on GitHub.
  2. Click on “Pull requests” and then “New pull request.”
  3. Select your branch (or fork) and compare it with the main branch.
  4. Fill out the pull request description with details about your news item.
  5. Submit the pull request.
  
The website maintainer will review your submission and merge it if everything looks good.

## Additional Tips

- **Formatting:**
  - Use headings, lists, and code blocks as needed.
  - Preview your changes (using GitHub’s preview feature) to ensure proper formatting.
  
- **Getting Help:**
  - If you run into any issues or have questions, please reach out to the website maintainer or refer to the [Contributing News FAQ](Contributing-News-FAQ).

Happy contributing!

# How to use Github Action as your free & no-code Medium Posts backup service
- Free: [About billing for GitHub Actions](https://docs.github.com/en/actions/learn-github-actions/usage-limits-billing-and-administration)
- Unlimited storage
- Version control of backup posts
- No Code, no need to know how to coding
- No Local Environment Requirement, no matter what is your computer environment, you can also use this on your smartphone :)

## Step 1. [Creating a new Github Repo](https://github.com/new)
![image](https://user-images.githubusercontent.com/33706588/171535481-76c7f62b-6ecd-4572-8088-6437fa2ea487.png)
- Repository name: Enter the name which you want
- Public or Private: everyone can see your repo if you set it to public

## Step 2. Creating an Action
![image](https://user-images.githubusercontent.com/33706588/171537318-c327e9de-5377-4bf4-a0d5-24841f1a53e3.png)
- Click **Actions** on top menu

![image](https://user-images.githubusercontent.com/33706588/171537452-35b91f77-33e1-4432-8d82-c8905ac9e757.png)
- Click **set up a workflow yourself**

![image](https://user-images.githubusercontent.com/33706588/171538198-76312026-69b8-4658-9d38-7bb8524aa634.png)
- (optional) Replace file name to `ZMediumToMarkdown.yml`
- Replace the entire content to:
```yml
name: ZMediumToMarkdown
on:
  workflow_dispatch:
  schedule:
    - cron: "10 1 15 * *" # At 01:10 on day-of-month 15. (once a month)

jobs:
  ZMediumToMarkdown:
    runs-on: ubuntu-latest
    steps:
    - name: ZMediumToMarkdown Automatic Bot
      uses: ZhgChgLi/ZMediumToMarkdown@main
      with:
        command: '-u YourMediumUserName'
```
- YourMediumUserName: replace to the Medium's username you want to backup ([or ref here to know others command](https://github.com/ZhgChgLi/ZMediumToMarkdown))
- cron: enter the schedule backup time when you want ([Expressions Tool](https://crontab.guru/))

![image](https://user-images.githubusercontent.com/33706588/171539874-ae268edc-547c-41bf-a300-2365b299970d.png)
- Click **Start Commit** button on the right-top and Click **Commit New File**

![image](https://user-images.githubusercontent.com/33706588/171540288-5ac4d557-1131-407f-97d7-2223017188f1.png)
- File Commit (Saved) Success!


### [2023/11 Update] Step 2-1. Change Workflow Permissions
Settings -> Actions -> General -> Workflow Permissions -> Read and write permissions -> ✅

![1_1ZHF9CIOMV8S12Xw2P4B8g](https://github.com/ZhgChgLi/ZReviewTender-deploy-with-github-action/assets/33706588/b2b04098-aff3-4d37-98cb-f04971e7bf1d.png)

## Step 3. Running backup for the first time manually
![image](https://user-images.githubusercontent.com/33706588/171540609-1118b239-63f0-4933-8f07-5ee19f6587c5.png)
- Click **Actions** on top menu
- Click the Action which you just created: `ZMediumToMarkdown`
- Click **Run workflow** button on the top-right
- Click **Run workflow** button

![image](https://user-images.githubusercontent.com/33706588/171541477-867865f8-fb62-412c-ac36-36a3d457e018.png)
- Refresh Page until the job is showing

![image](https://user-images.githubusercontent.com/33706588/171542075-dbf78987-2877-48ef-82b0-f5dd20319a94.png)
![image](https://user-images.githubusercontent.com/33706588/171542095-8de46fcc-9271-40bb-b30b-0a729ba4e475.png)
- Click into `ZMediumToMarkdown` job to know current backup process
- Waiting download process (I have 65 posts and take about 10 minutes to download)

![image](https://user-images.githubusercontent.com/33706588/171542255-43783826-2523-48b8-88a2-08ff89a2865f.png)
- You'll see Succes Status if finished downloading

## Check backup posts
![image](https://user-images.githubusercontent.com/33706588/171542473-0317f9f9-3710-415d-a5f4-0d8d9008f1fd.png)
- Click **Code** on top menu
- Click **Output** Folder

**Make Sure the backup job in action is finished & successful, or you won't see any output result.**

![image](https://user-images.githubusercontent.com/33706588/171542580-d833444c-b6a1-498d-9df8-9b772e55a48e.png)
- All set!

# Suspend auto-backup job

![image](https://user-images.githubusercontent.com/33706588/171542868-b0821697-360d-468f-8e94-f27d8d61d3ed.png)
- Click **Actions** on top menu
- Click the Action which you just created: `ZMediumToMarkdown`
- Click **...** button on top-right
- Click **Disable workflow**
- auto-backup job will be suspended

# Edit Medium's user or backup schedule
![image](https://user-images.githubusercontent.com/33706588/171543120-142244b1-9355-4116-a56f-85c9de3bdf0b.png)
- Click **Actions** on top menu
- Click the Action which you just created: `ZMediumToMarkdown`
- Click action file **ZMediumToMarkdown.yml** on top-left

![image](https://user-images.githubusercontent.com/33706588/171543261-c3008604-dca3-4999-9de4-6959643616f3.png)
- Click **Pen Icon** button on top-right
- ref Creating an Action up above


# Example Repo
https://github.com/ZhgChgLi/ZMediumToMarkdown-github-action

### If you are facing Run ZMediumToMarkdown Automatic Bot Failed ❌
```
remote: Write access to repository not granted.
fatal: unable to access 'https://github.com/zhgtest/test-init/': The requested URL returned error: 403
Error: Invalid status code: 128
    at ChildProcess.<anonymous> (/home/runner/work/_actions/stefanzweifel/git-auto-commit-action/v4/index.js:17:19)
    at ChildProcess.emit (node:events:513:28)
    at maybeClose (node:internal/child_process:1100:16)
    at Process.ChildProcess._handle.onexit (node:internal/child_process:304:5) {
  code: 128
}

Error: Invalid status code: 128
    at ChildProcess.<anonymous> (/home/runner/work/_actions/stefanzweifel/git-auto-commit-action/v4/index.js:17:19)
    at ChildProcess.emit (node:events:513:28)
    at maybeClose (node:internal/child_process:1100:16)
    at Process.ChildProcess._handle.onexit (node:internal/child_process:304:5)
```

Please follow step 2-1 and retry running github action.


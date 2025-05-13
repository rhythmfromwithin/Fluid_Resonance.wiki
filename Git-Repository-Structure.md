# Git Repository Structure:

1. `1_Review/` - Local Git repository (no remote)

* Track editing history
* Never pushed to GitHub
* Private version control


2. `2_Publishing/` - Git repository with GitHub remote

* Only for final, ready-to-publish content
* Pushed to GitHub
* Public-facing content


## Benefits of This Setup:

1. **Private editing history**: All your drafts, revisions, and edits in 1_Review stay private
1. **Clean public history**: Only polished, final content in 2_Publishing goes to GitHub
1. **Full version control**: You can track changes, revert edits, and see history in both folders
1. **Selective publishing**: Only when you change status to ReadyForPublish does content move to the public repository

## Daily Workflow:

1. **Edit** files in `1_Review` and commit changes locally:

``bash ``

``cd 1_Review``

``git add myfile.md``

``git commit -m "Fixed typos in section 3"``


2. When ready to publish, change status to `ReadyForPublish`

3. Run `process_ready_articles.py` - it moves the file to `2_Publishing`

4. The `publish_workflow.py` handles the public Git push to GitHub
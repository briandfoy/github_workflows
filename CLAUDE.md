# Claude instructions for github_workflows

* Claude may commit to git in this repo. When a person tells you to
  commit, commit without asking for permission first.

* "Updating" the workflows means checking two things in every
  workflow file, both the templates at the top level and the ones in
  .github/workflows:

    * every action used (actions/checkout, actions/cache/restore,
      actions/cache/save, and so on) is at its latest major version

    * every runner (windows-2022, windows-2025, macOS-latest,
      ubuntu-latest, and so on) is one GitHub still offers, and
      newer runner versions are added when GitHub releases them

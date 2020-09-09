`UniVRM` Contributing Guidelines.

## Get involved in `UniVRM` development

Since `UniVRM` is released as the Open Source Software, anyone interested in participating in the development of `UniVRM` is welcome.

Bug reports/fixes, discussions and improvement proposals are managed by GitHub's Issue and Pull Request.

## Issues

You can report bugs or submit proposals for UniVRM improvements via [Issues](https://github.com/vrm-c/UniVRM/issues). Make the title clear so everyone can quickly understand the topic of the issue, and make sure one issue is just for one topic.

[Create issues here](https://github.com/vrm-c/UniVRM/issues/new/choose).

### Pull requests

You can submit bug fixes or implementations of UniVRM improvements via [Pull requests](https://github.com/vrm-c/UniVRM/pulls). 
We recommend creating an issue describing about what features/improvements you plan to add into UniVRM before sending the pull request. For UniVRM documents or bug fixes, feel free to send the pull request directly. Thanks!

The details about how to create a pull request are described below.

## How to create a pull request

There are two ways to create a pull request to merge the modified UniVRM version into the master branch of UniVRM:

### Edit UniVRM Files on Github

Suitable for small changes in documents and typo corrections.
Please refer to [Editing files in another user's repository](https://help.github.com/articles/editing-files-in-another-user-s-repository/).

### Edit UniVRM files locally

1. Fork `vrm-c/UniVRM` and then clone into the local directory
1. Update submodules in UniVRM: `git submodule update --init --recursive`
1. Create a branch: `git checkout -b hogehoge`
1. Edit files
1. To verify the changes, [add tests](##Run-UniVRM-tests) and make sure they are passed (nice to have)
1. Commit the changes
1. Push to the forked repository
1. Send the Pull Request

The details about how to develop UniVRM locally are described below:

## Develop UniVRM locally

Here we introduce how to build a Unity project of UniVRM and run UniVRM tests. 

### Build UniVRM project

Since the cloned `UniVRM` folder can be recognized as a Unity project, just open it by Unity, and a UniVRM project can then be built. 

There are two points to be aware of:

- For the first-time use of UniVRM, update submodules first: `git submodule update --init --recursive`
- Currently the version of Unity project for UniVRM is `2018.4.25f1`. Please do not commit changes related to the project settings

### Run UniVRM tests

From the menu, navigate to `Window -> General` and click on `Test Runner`. A window will pop up and show a list of tests for `UniVRM`. Simply click the `Run All` or `Run Selected` button to run UniVRM tests.

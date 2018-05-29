### Week: May 22, 2018 - May 29, 2018

##### Works:
- [x] Build the project
  - [x] Build `WALA`
  - [x] Build `Swift-WALA`
  - [x] Build `Swift` for WALA integration
- [x] Understand source code to get idea of how Swift and WALA interacts
- [ ] Understand source code to get idea where and how to make change
- [ ] Learn about Swift Intermediate Language
- [ ] Make a small contribution just to get things started

##### Difficulties:
- CMake code in `themaplelab/swift` is no longer compatible with latest LLVM - which results in bunch of errors when building Swift for WALA integration following Jeff's installation notes. [Here is a stack trace of the errors](https://paste.ubuntu.com/p/YYgjdwqMGk/). This caused me quite a bit of problem when building the project. Upstream `apple/swift` incorporated those changes into their CMake codes but we haven't so far. I guess we need to do a rebase with `apple/swift` repo regularly to avoid this type of problems in future.

##### Next Week:
- Upcoming
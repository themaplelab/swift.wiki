### Week: August 21, 2018 - August 28, 2018

##### Works:
- Worked on `end_lifetime` instruction
- Fixed build break of wala branch

##### Difficulties and Blockers:
- Not much

##### Next Week:
- Didn't decide yet

***

### Week: August 1, 2018 - August 7, 2018

##### Works:
- Worked on `mark_function_escape` instruction
- Scanned for test files from #53 up to #36 to list down instruction not been covered yet.

##### Difficulties and Blockers:
- Not much

##### Next Week:
- Work on `end_lifetime` instruction

***

### Week: July 25, 2018 - July 31, 2018

##### Works:
- Worked on `pointer_to_address` instruction
- Worked on `mark_uninitialized` instruction

##### Difficulties and Blockers:
- Not that much

##### Next Week:
- Test file no 53 is complete. Find out new instruction from other test files.

***

### Week: July 18, 2018 - July 24, 2018

##### Works:
- Completed `tuple_extract` instruction handling

##### Difficulties and Blockers:
- Not that much

##### Next Week:
- Incorporate reviews of pull request into the `tuple_extract` instruction handling
- Work on `pointer_to_address` instruction (Issue 81)

***

### Week: July 11, 2018 - July 17, 2018

##### Works:
- Worked on `tuple_extract` instruction (Incomplete)
- Completed `index_addr` instruction

##### Difficulties and Blockers:
- Not that much

##### Next Week:
- Complete `tuple_extract` instruction (Issue 78)
- Start working on `tail_addr` instruction

***

### Week: July 4, 2018 - July 10, 2018

##### Works:
- [x] Had discussion with Mark for better understanding
- [x] Support `index_addr` instruction (Issue 77) 

##### Difficulties and Blockers:
- Not that much.

##### Next Week:
- Support `tuple_extract` instruction (Issue 78)

***

### Week: June 20, 2018 - July 3, 2018

##### Works:
- [x] Gained some momentum on understanding SIL instructions. Made little bit of study on SIL and now the dexcription of SIL documentation doesn't seem as vague as it used to appear before.
- [ ] Support `index_addr` instruction (Issue 77)

##### Difficulties and Blockers:
- Not that much.

##### Next Week:
- Complete `index_addr` instruction (Issue 77)
- Support `tuple_extract` instruction (Issue 78)

***

### Week: June 13, 2018 - June 19, 2018

##### Works:
- [x] Added WALA support for `dealloc_box` instruction
- [x] Made SymbolTable modification from `alloc_stack` instruction support 

##### Difficulties and Blockers:
- Was out of city and was at some place with limited internet access. So didn't have much opportunity to learn and do anything new.

##### Next Week:
- Pick up some instruction to work on which would necessitate both of the data structures - `SymbolTable` and `NodeMap`.

***

### Week: June 6, 2018 - June 12, 2018

##### Works:
- [x] Removed duplicate definition of `visitMetatypeInst` function
- [ ] Get and idea of when and which SIL instruction affects `SymbolTable`, `NodeMap` and `NodeList`
- [ ] If possible add support for new instruction that affects these data structures

##### Difficulties and Blockers:
- Couldn't grasp at which occasion the data structures would be modified. So couldn't support any new instruction that needs modification of the data structures.

##### Next Week:
- Upcoming

***

### Week: May 30, 2018 - June 5, 2018

##### Works:
- [x] Understand source code to get idea where and how to make change
- [ ] Learn about Swift Intermediate Language
- [x] Make a small contribution just to get things started.
- [x] Added support for `dealloc_stack` instruction

##### Difficulties and Blockers:
- Lost track at a point from `SILWalaInstructionVisitor:visitSILBasicBlock`.  Plus couldn't figure out answers to some of my questions regarding the source code and our changes. So couldn't find out complete flow and concept is unclear.

##### Next Week:
- Get and idea of when and which SIL instruction affects SymbolTable, NodeMap and NodeList
- If possible add support for new instruction that affects these data structures


***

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
- Understand source code to get idea where and how to make change
- Make a small contribution just to get things started
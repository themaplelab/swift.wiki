## Date: Jan 23, 2018

##### Learned:
- SIL language.
- Swift infrastructure.
- I found a bug and reported to upstream https://bugs.swift.org/browse/SR-6819.

##### Next Week:
- Help refactor the code.
- Fix ApplyInst crash.

## Date: Jan 30, 2018

##### Past Week:
- Fix ApplyInst crash https://github.com/themaplelab/swift/pull/13 and also fixes two potential crashes related to pointer cast.
- Use `SILInstructionVisitor` to replace the switch block in `InstrKindInfoGetter.h`. https://github.com/themaplelab/swift/pull/14

##### Learned:
- SILInstructionVisitor

##### Next Week:
- Refactor code.
- Support more instructions.

## Date: Feb 6, 2018

##### Past Week:
- Finished code refactoring.

##### Next Week:
- Refactor code
- Support more instructions


## Date: Feb 13, 2018

#### Past Week:
- Code Review #7
- Canonical SIL or SILGen SIL #18
- Help with fixing `handleAllocBoxInst()`


#### Learned
- box_alloc instruction

#### Next Week:

- `BeginApplyInst`
- Instruction folding

## Date: Feb 27, 2018

#### Past Week:
- Float literal
  - required passes `addMandatoryInlining` and `addDiagnosticConstantPropagation`
- Simplify build process
  - Upload .so file to maven repo.

#### Learned

- Optimization passes

#### Next Week:

- `BeginApplyInst` (working on)

## Date: Mar 6, 2018

#### Past Week:

- Refactored `ApplySite`. https://github.com/themaplelab/swift/pull/21
- Support `BeginApplyInst` https://github.com/themaplelab/swift/issues/20

#### Next Week:

- Optimization passes.
  function test2() public returns (uint8) {
    return 2;
  }

## Date: Mar 13, 2018

#### Past Week:

- Support `BeginApplyInst` https://github.com/themaplelab/swift/pull/24
- Code review https://github.com/themaplelab/swift/pull/23
- Fix potential crash for `ApplyInst`; merge conflicts. https://github.com/themaplelab/swift/pull/21

#### Next Week:

- `partial_apply` instruction

## Date: Mar 20, 2018

#### Past Week:

- Fix segfault in `handleAllocBoxInst()`. https://github.com/themaplelab/swift/pull/26
- Test curried functions in WALA.

#### Difficulties:

- Curried functions are handled differently between Java and Swift.

#### Next Week:

- `partial_apply` instruction

## Date: Mar 20, 2018  function test2() public returns (uint8) {
    return 2;
  }


#### Past Week:

- Support `partial_apply` instruction
- Code review https://github.com/themaplelab/swift/pull/28 https://github.com/themaplelab/swift/pull/27
- Test optimization passes

#### Learnt:

Some instructions will not be used for raw SIL.

#### Difficulties:

- The compiler crashes when optimization passes are added.

#### Next Week:

- Optimization passes.

## Date: April 3, 2018

#### Past Week:

- `switch_value` instruction.
- Print unhandled instructions.
- Resolve conflicts.

#### Next Week:

- Wrap up.
- Support switch statement.

## Date: April 10, 2018

#### Past Week:

- `switch_value` instruction.
- `cond_br` instruction

#### Next Week:
- Refactor?


## Date: July 3, 2018

#### Past Week:

- Move files to swift-wala repo.

#### Next Week:
- Add more functions in swift-wala.

## Date: July 3, 2018

#### Past Week:

- Move files to swift-wala repo.

#### Next Week:
- Prepare to move to swift-wala repo.
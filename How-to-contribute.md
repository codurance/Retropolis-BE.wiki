## Development flow
We use the [GitHub Flow](https://guides.github.com/introduction/flow/).

## Branching

Our branch name convection consists of 2 parts separated each word by dashes.
1. The type
1. A few words of the problem you are solving

Here are all the possible types:

| Type          | Description                                                       |
| -------------- | ----------------------------------------------------------------- |
| `fix` | A bug or an issue                             |
| `feat`         | A new feature to the product                                      |
| `enc`       | An encashment that has to be made.      |

> **For example:** If you work on a task to fix the color of a component you could create a branch called `fix-card-color`.

## Opening a Pull Request

**Before submitting a pull request, please make sure the following is done:**

* Run: `mvn test` and ensure tests are passing.
* Run: `mvn install` to ensure project packages correctly.

Rules: 
* Pull requests should contain the GitHub issue (if there is one), or the Trello card task.
* A software developer must be assigned from the @unicrons team as a reviewer in order to review the PR.
* The owner of the PR is responsible for merging the PR and removing the branch.
* We use Merging instead of Rebasing.

## Code Style

The project uses [Google Java Style Guide](https://google.github.io/styleguide/javaguide.html). You can follow [this guide](https://github.com/codurance/Retropolis-BE/wiki/Code-Style) on how to set it up on your Intellij.

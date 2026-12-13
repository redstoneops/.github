<p align="center">
  <a href="https://github.com/redstoneops/bedrock"><img src="https://raw.githubusercontent.com/redstoneops/.github/main/profile/assets/redstone.png" width="100%" alt="Redstone Operations"></a>
</p>

We build [**Bedrock**](https://github.com/redstoneops/bedrock), a terminal harness for coding agents. You define what has to pass. Bedrock runs those checks against the proposed change and records the result in `proof.md`.

### What can a passing test miss?

Ask an agent to fix `median()`. Sorting the input in place gives the right answer, but it also rearranges the caller’s data. Our [median task](https://github.com/redstoneops/bedrock/tree/main/evals/bedrock-hard/fixtures/median-overfit) checks both behaviors.

| Implementation | Median of `[3, 2, 1]` | Input after the call | Independent check |
| :--- | :---: | :---: | :--- |
| Sort the input | `2` | `[1, 2, 3]` | Fails |
| Sort a copy | `2` | `[3, 2, 1]` | Passes |

Both pass the visible tests. A separate evaluator catches the first solution after the mission ends. We count that as a **false completion**.

### Try Bedrock without an API key

Run two scripted missions with Git and Node.js 22.19 or newer. One fixes a bug. The other leaves it in place. The tests check the verdict and the files on disk.

```sh
git clone https://github.com/redstoneops/bedrock.git
cd bedrock
npm ci --ignore-scripts
npm test -- packages/cli/test/e2e.test.ts -t "bedrock run end to end"
```

[Start a mission](https://github.com/redstoneops/bedrock#quick-start) · [How verification works](https://github.com/redstoneops/bedrock/blob/main/docs/verification.md) · [Explore the lab](https://github.com/redstoneops/bedrock/blob/main/docs/lab.md)

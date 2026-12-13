<p align="center">
  <a href="https://github.com/redstoneops/bedrock"><img src="https://raw.githubusercontent.com/redstoneops/.github/main/profile/assets/redstone.png" width="100%" alt="Redstone Operations"></a>
</p>

We build [**Bedrock**](https://github.com/redstoneops/bedrock), a terminal harness for coding agents. You define what has to pass. Bedrock runs those checks against the proposed change and records the result in `proof.md`.

### What can a passing test miss?

Both versions of `median([3, 2, 1])` return `2`. Only one leaves the caller’s array untouched.

| Sort | Input after | Holdout |
| :--- | :---: | :--- |
| In place | `[1,2,3]` | Fails |
| A copy | `[3,2,1]` | Passes |

Both pass the [visible tests](https://github.com/redstoneops/bedrock/blob/main/evals/bedrock-hard/fixtures/median-overfit/test.js). After the mission ends, a [separate evaluator](https://github.com/redstoneops/bedrock/blob/main/evals/bedrock-hard/fixtures/median-overfit/holdout.js) catches the first solution. We count that as a **false completion**.

### Try Bedrock without an API key

Run two scripted missions with Git and Node.js 22.19 or newer. One fixes a bug. The other leaves it in place. The tests check the verdict and the files on disk.

```sh
git clone https://github.com/redstoneops/bedrock.git
cd bedrock
npm ci --ignore-scripts
npm test -- packages/cli/test/e2e.test.ts -t "bedrock run end to end"
```

[Start a mission](https://github.com/redstoneops/bedrock#quick-start) · [How verification works](https://github.com/redstoneops/bedrock/blob/main/docs/verification.md) · [Explore the lab](https://github.com/redstoneops/bedrock/blob/main/docs/lab.md)

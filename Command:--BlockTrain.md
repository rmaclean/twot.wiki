# BlockTrain 🚂

This command will allow you to block or mute a user **and ** all their followers. 

## Important: BlockTrain and people who you follow already

People who you already follow will not be blocked/muted by the BlockTrain.

## Synopsis
<pre><strong>twot BlockTrain</strong> [--dryrun] [--log | -l] [--target | -t &lt;username&gt;]] [--mute | -m]</pre>
or
<pre><strong>twot blocktrain</strong> [--dryrun] [--log | -l] [--target | -t &lt;username&gt;]] [--mute | -m]</pre>
or
<pre><strong>twot bt</strong> [--dryrun] [--log | -l] [--target | -t &lt;username&gt;]] [--mute | -m]</pre>

## Options
- `target <username>` or `-t <username>`: This specifies the account to target. This account will be blocked or muted and then all accounts who follow them will be blocked/muted as well.
- `--mute` or `-m` <sup>(optional)</sup>: Mute an account and their followers, rather than block them which is the default.
- `--log` or `-l` <sup>(optional)</sup>: This option will produce a log file of every account which was impacted by the BlockTrain. This is useful as to have as a way to undo the changes using the unblock command.
- `--dryrun` <sup>(optional)</sup>: This option will ensure no actions are actually made to the target or their followers.

## Examples

Block an account, in this example @fakeacccount, and their followers
```
twot BlockTrain fakeaccount
```

Mute an account, in this example @fakeacccount, and their followers
```
twot bt fakeaccount -m
```

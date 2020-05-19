# Unblock 🔁

The unblock command will unblock or unmute a single person, a group of people (from a file) or everyone you have blocked/muted. 

The file option understands the log files produced by other commands, like [BlockTrain](/rmaclean/twot/wiki/Command:--BlockTrain), so if you produce that file you can use Unblock to undo the changes.

## Synopsis
<pre><strong>twot unblock</strong> [--dryrun] [--target | -t &lt;username&gt;] [--all] [--file | -f &lt;file&gt;] [--unmute] [--log | -l]</pre>
or
<pre><strong>twot Unblock</strong> [--dryrun] [--target | -t &lt;username&gt;] [--all] [--file | -f &lt;file&gt;] [--unmute] [--log | -l]</pre>
or
<pre><strong>twot un</strong> [--dryrun] [--target | -t &lt;username&gt;] [--all] [--file | -f &lt;file&gt;] [--unmute] [--log | -l]</pre>

## Options
- `--target <username>` or `-t <username>` <sup>(optional)</sup>: Specifies a single account to be unblocked/unmuted. 
- `--all` <sup>(optional)</sup>: Will unblock all accounts already blocked. When paireed with the `unmute` option, it will unmite all accounts already muted.
- `--file <filename>` or `-f <filename`>  <sup>(optional)</sup>: Will unblock/unmute each account in the file.
- `--unmute`<sup>(optional)</sup>: Will unmute, rather than unblock, accounts.
- `--log` or `-l` <sup>(optional)</sup>: This option will produce a log file of every account which was impacted by the Unblock command. 
- `--dryrun` <sup>(optional)</sup>: This option will ensure no actions are actually made to the accounts.

## File structure
The file structure for the `file` option needs to be a text file with each account on a new line. 
If a line starts with a `#` it is ignored. If a line has a comma in it, only the content before the comma will be processed. If a line (after the previous two rules have been applied) has a space in it, it will be ignored.

The file structure matches the log files produced by other commands so it makes those log files a handy undo option.

### Example
```
account1
#account2
account3,account4
account5, account6
account7, anything else
account 8 
```

If the above file was provided then action would be take against `account1`, `account3`, `acccount5`, and `account7`.

## Examples

Unblock a single account
```
twot unblock -t account
```

Unmute a single account
```
twot un -t account --unmute
```

Unblock everyone you have previously blocked
```
twot un --all
```

Unmute everyone in a file and one additional account
```
twot un --unmute --file clean.log -t account
```
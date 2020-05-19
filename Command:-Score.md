# Score 🥅

The Score command is the companion command to [Clean](/rmaclean/twot/wiki/Command:-Clean/rmaclean/twot/wiki/Command:-Clean), in that it runs the same logic but score is used to produce a report which will allow you to tweak your settings for the clean command by producing a file of each of your followers and the score they get.

## Synopsis
<pre><strong>twot Score</strong> [--score | -s &lt;min score&gt;]]</pre>
or
<pre><strong>twot s</strong> [--score | -s &lt;min score&gt;]]</pre>

## Options
- `--score <min score>` or `-s <min score>` <sup>(optional)</sup>: This is the minimum score an account to be logged, below this they will not be logged. The default is 0.85. 

## Notes
There is no `dryrun` or `log` options as this makes no changes to accounts and always logs.
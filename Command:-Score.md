# Score 🥅

The Score command is the companion command to [Clean](/rmaclean/twot/wiki/Command:-Clean/rmaclean/twot/wiki/Command:-Clean), in that it runs the same logic but the Score command is used to produce a report which will allow you to tweak your settings for the clean command by producing a file of each of your followers and the score they get.

The rules for scoring and how to change them are detailed on the [Scoring Rules](/rmaclean/twot/wiki/Scoring-Rules) page.

## Important: Score and people who you follow already

People who you already follow will not be processed by the Score command as they cannot be removed by clean.

## Synopsis
<pre><strong>twot Score</strong> [--score | -s &lt;min score&gt;]]</pre>
or
<pre><strong>twot s</strong> [--score | -s &lt;min score&gt;]]</pre>

## Options
- `--score <min score>` or `-s <min score>` <sup>(optional)</sup>: This is the minimum score an account to be logged, below this they will not be logged. The default is 0.85. 

## Notes
There is no `dryrun` or `log` options as this makes no changes to accounts and always logs.
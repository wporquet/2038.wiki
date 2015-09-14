<html>
<body>
<p style="margin-bottom: 0in; font-family: utopia;" align="center"><b>The
Project 2038 Frequently Asked Questions (FAQ)</b><br>
<span style="font-style: italic;">updated August 15, 2007</span><br>
</p>
<p style="margin-bottom: 0in; font-family: utopia;" align="center"><i><font
 color="#000000">Warning: Dates in calendar are closer than they
appear!
</font></i></p>
<p style="margin-bottom: 0in; font-family: utopia;" align="center"><font
 color="#000000"><i><font color="#000000">Authors
note: I am grateful and indebted to the many fellow geeks out
there</font></i><br>
<i><font color="#000000">who have helped support
my year 2038 readiness project.</font></i><br>
<i><font color="#000000">Without
your encouragement, this Web page would be a cobweb site on
</font></i><i><font color="#000000"><a href="http://archive.org/"
 target="_blank" onclick="return top.js.OpenExtLink(window,event,this)">archive.org</a>
by now. </font></i>
</font></p>
<i>Who says I don't have fans? :-)</i>
<pre>
Mister Porquet,

I was appalled when I came across your 2038.org website.
This liberal propaganda makes me ashamed that internet or even computers exist.

Simply put, the Y2k38 bug isn't coming.

Obviously you have ulterior motives. It disgusts me that our children's minds
are filled with such outrageous ideas. The Y2k disaster never came and it's
time that we stop living in fear of these lies that fill the internet.

William, please take down your site. This is madness.

Sincerely,
Pat Metzner
--
Oh, hello Pat,

Wow, to think this little gem of an email almost got lost in my spam folder...

Unless you'd actually like to discuss or debate something to do with the year
2038 bug, I suggest you go rant elsewhere. There's lots of perfectly good
liberal propaganda with ulterior motives elsewhere on the Net you can chew on.

Sincerely,
W.
</pre>
<p style="font-family: utopia;"><font color="#000000"><br>
<a href="#What_is_the_year_2038_bug">What
is the year 2038 bug</a><a href="#What_is_the_year_2038_bug">?</a><br>
<a href="#What_causes_it">What
causes it?</a><br>
<a href="#What_operating_systems_and_platforms_are_affected_by_it">What
operating systems, platforms, and applications are affected by it?</a><br>
<a href="#What_can_I_do_about_it">What
can I do about it?</a><br>
<a href="#How_is_the_2038_problem_related_to_the_John_Titor_story">How
is the 2038 problem related to the John Titor story?</a><br>
<a
href="#Where_can_I_find_more_information_about_it_and_other_date-related_bugs">Where
can I find more information about it and other date-related
bugs?</a><br>
<br>
<b><a name="What_is_the_year_2038_bug"></a>What is the year 2038 bug?</b><br>
<br>
In the
first month of the year 2038 C.E. many computers will encounter a
date-related bug in their operating systems and/or in the
applications they run. This can result in incorrect and grossly
inaccurate dates being reported by the operating system and/or
applications. The effect of this bug is hard to predict, because many
applications are not prepared for the resulting "skip" in
reported time - anywhere from 1901 to a "broken record"
repeat of the reported time at the second the bug occurs. Also, <a
 href="http://www.exit109.com/%7Eghealton/y2k/yrexamples.html#_History.Leap"
 target="_blank" onclick="return top.js.OpenExtLink(window,event,this)">leap
seconds</a> may make some small
adjustment to the actual time the bug expresses itself.<font
 color="#000000">
I expect this bug to cause serious problems on many platforms,
especially Unix and Unix-like platforms, because these systems will
"run out of time". Starting at </font>GMT 03:14:07,
Tuesday, January 19, 2038, <font color="#000000">I fully expect to
see lots of systems around the world breaking magnificently:
satellites falling out of orbit, massive power outages (like the 2003
North American blackout), hospital life support system failures,
phone system interruptions (including 911 emergency services),
banking system crashes, etc. One second after this critical second,
many of
these systems will have wildly inaccurate date settings, producing
all kinds of unpredictable consequences. In short, many of the dire
predictions for the year 2000 are much more likely to actually occur
in the year 2038! Consider the year 2000 just a dry run. In case you
think we can sit on this issue for another 30 years before addressing
it, consider that reports of temporal echoes of the 2038
problem are already starting to appear in future date calculations
for mortgages and vital statistics! <b><i>Just wait til January 19, 2008, when 30-year mortgages will start to be calculated.</i></b></font> (Update: this has started to happen, so I hear from my banking friends, though it's a problem that's been mitigated via "manual desks", Excel spreadsheets, and macros.)
<br><br>
<b><a name="What_causes_it"></a>What
causes it?</b><br>
<br>
What makes January 19, 2038 a special day? Unix
and Unix-like operating systems do not calculate time in the
Gregorian calendar, they simply count time in seconds since their
arbitrary "birthday", GMT 00:00:00, Thursday, January 1,
1970 C.E. The industry-wide practice is to use a 32-bit variable for
this number (32-bit signed time_t). Imagine an odometer with 32
wheels, each marked to count from 0 and 1 (for base-2 counting), with
the end wheel&nbsp; used to indicate a positive or negative integer.
The largest possible value for this integer is 2**31-1 =
2,147,483,647 (over two billion). 2,147,483,647 seconds after Unix's
birthday corresponds to GMT 03:14:07, Tuesday, January 19, 2038. One
second later, many Unix systems will revert to their birth date (like
an odometer rollover from 999999 to 000000). Because the end bit
indicating positive/negative integer may flip over, some systems may
revert the date to 20:45:52, Friday, December 13, 1901 (which
corresponds to GMT 00:00:00 Thursday, January 1, 1970 minus 2**31
seconds). Hence the media may nickname this the <b><i>"Friday
the Thirteenth Bug"</i></b>. I have read unconfirmed reports
that the rollover could even result in a system time of December 32,
1969 on some legacy systems!<b><br>
<br>
<a name="What_operating_systems_and_platforms_are_affected_by_it"></a>What
operating systems,
platforms, and applications are affected by it?</b><br>
<font size="4"><font color="#000000"><br>
</font></font>A
quick check with the following Perl script may help determine if your
computers will have problems (this requires Perl to be installed on
your system, of course):</font></p>
<div style="margin-left: 40px; font-family: utopia;"><code><font
 color="#000000"><font size="4">#!/usr/bin/perl</font></font></code><font
 color="#000000"><br>
<code><font size="4">#</font></code><br>
<code><font size="4">#
I've seen a few versions of this algorithm</font></code><br>
<code><font size="4">#
online, I don't know who to credit. I assume</font></code><br>
<code><font size="4">#
this code to be GPL unless proven otherwise.</font></code><br>
<code><font size="4">#
Comments provided by William Porquet, February 2004.</font></code><br>
<code><font size="4">#
You may need to change the line above to </font></code><br>
<code><font size="4">#
reflect the location of your Perl binary</font></code><br>
<code><font size="4">#
(e.g. "#!/usr/local/bin/perl").</font></code><br>
<code><font size="4">#
Also change this file's name to '2038.pl'.</font></code><br>
<code><font size="4">#
Don't forget to make this file +x with "chmod".</font></code><br>
<code><font size="4">#
On Linux, you can run this from a command line like this:</font></code><br>
<code><font size="4">#
./2038.pl</font></code><br>
<code><font size="4">use
POSIX;</font></code><br>
<code><font size="4">#
Use POSIX (Portable Operating System Interface),</font></code><br>
<code><font size="4">#
a set of standard operating system interfaces.</font></code><br>
<code><font size="4">$ENV{'TZ'}
= "GMT";</font></code><br>
<code><font size="4">#
Set the Time Zone to GMT (Greenwich Mean Time) for date
calculations.</font></code><br>
<code><font size="4">for
($clock = 2147483641; $clock &lt; 2147483651; $clock++)</font></code><br>
<code><font size="4">{</font></code><br>
<code>&nbsp;&nbsp;&nbsp;
<font size="4">print ctime($clock);</font></code><br>
<code><font size="4">}</font></code><br>
<code><font size="4">#
Count up in seconds of Epoch time just before and after the critical
event.</font></code><br>
<code><font size="4">#
Print out the corresponding date in Gregorian calendar for each
result.</font></code><br>
<code><font size="4">#
Are the date and time outputs correct after the critical event
second?</font></code><br>
</font></div>
<p style="margin-bottom: 0in; font-family: utopia;">
<font color="#000000"><br>
I have
only seen a mere handful of operating systems that appear to be
unaffected by the year 2038 bug so far. For example, the output of
this script on Debian GNU/Linux (kernel 2.4.22):</font></p>
<p style="margin-left: 0.42in; margin-bottom: 0in; font-family: utopia;"><font
 color="#000000">#
./2038.pl<br>
<code><font size="4"><font color="#000000">Tue
Jan 19 03:14:01 2038</font></font></code><br>
<code><font size="4"><font color="#000000">Tue
Jan 19 03:14:02 2038</font></font></code><br>
<code><font size="4"><font color="#000000">Tue
Jan 19 03:14:03 2038</font></font></code><br>
<code><font size="4"><font color="#000000">Tue
Jan 19 03:14:04 2038</font></font></code><br>
<code><font size="4"><font color="#000000">Tue
Jan 19 03:14:05 2038</font></font></code><br>
<code><font size="4"><font color="#000000">Tue
Jan 19 03:14:06 2038</font></font></code><br>
<code><font size="4"><font color="#000000">Tue
Jan 19 03:14:07 2038</font></font></code><br>
<code><font size="4"><font color="#000000">Fri
Dec 13 20:45:52 1901</font></font></code><br>
<code><font size="4"><font color="#000000">Fri
Dec 13 20:45:52 1901</font></font></code><br>
<code><font size="4"><font color="#000000">Fri
Dec 13 20:45:52 1901</font></font></code></font></p>
<p style="margin-bottom: 0in; font-family: utopia;"><font
 color="#000000"><br>
Windows
2000 Professional with ActivePerl 5.8.3.809 fails in such a manner
that it stops displaying the date after the critical second<font
 size="4"><font color="#000000">:</font></font></font></p>
<p style="margin-left: 0.42in; margin-bottom: 0in; font-family: utopia;"><code><font
 color="#000000"><font size="4"><font color="#000000">C:\&gt;perl
2038.pl</font></font></font></code><font color="#000000"><br>
<code><font size="4"><font color="#000000">Mon
Jan 18 22:14:01 2038</font></font></code><br>
<code><font size="4"><font color="#000000">Mon
Jan 18 22:14:02 2038</font></font></code><br>
<code><font size="4"><font color="#000000">Mon
Jan 18 22:14:03 2038</font></font></code><br>
<code><font size="4"><font color="#000000">Mon
Jan 18 22:14:04 2038</font></font></code><br>
<code><font size="4"><font color="#000000">Mon
Jan 18 22:14:05 2038</font></font></code><br>
<code><font size="4"><font color="#000000">Mon
Jan 18 22:14:06 2038</font></font></code><br>
<code><font size="4"><font color="#000000">Mon
Jan 18 22:14:07 2038</font></font></code></font></p>
<p style="font-family: utopia;"><font color="#000000"><br>
So far, the few operating systems
that I haven't found susceptible to the 2038 bug include very new
versions of Unix and Linux ported to 64-bit platforms. Recent versions
of QNX seems to take the temporal transition in stride. If you'd like
to try this 2038 test yourself on whatever operating systems and
platforms you have handy, download the Perl source code <a
 href="http://maul.deepsky.com/%7Emerovech/2038.perl.txt">here</a>.
A gcc-compatible ANSI C work-alike version is available <a
 href="http://maul.deepsky.com/%7Emerovech/2038.c.txt">here</a>.
A Python work-alike version is available <a
 href="http://maul.deepsky.com/%7Emerovech/2038.python.txt">here</a>.
Feel free to <a href="mailto:william@2038.org">email</a>
your output to me for inclusion on a future revision of this Web
page. I have collected many <a
 href="http://www.deepsky.com/%7Emerovech/outputs.html">reader-submitted
sample outputs</a> from various
platforms and operating systems and posted them here.<br>
<br>
For a
recent relevant example of the wide-spread and far-reaching extent of
the 2038 problem, consider the Mars rover Opportunity that had a
software crash which resulted in it "phoning home" <a
 href="http://marsrovers.jpl.nasa.gov/spotlight/20040831.html"
 target="_blank" onclick="return top.js.OpenExtLink(window,event,this)">while
reporting the year as 2038</a> (see
paragraph under heading "Condition Red").</font></p>
<p style="font-family: utopia;" align="left"><font color="#000000"><font
 color="#000000">A
large number of machines, platforms, and applications could be
affected by the 2038 problem. Most of these will (hopefully) get
decommissioned before the critical date. However, it is possible that
some machines going into service now, or legacy systems which have
never been upgraded due to budget constrains, may still be operating
in 2038. These may include process control computers, space probe
computers, embedded systems in traffic light controllers, navigation
systems, etc. It may not be possible to upgrade many of these
systems. For example, <a
 href="http://web.archive.org/web/20021101014654/http://www.infowar.com/iwftp/risks/Risks-14/risks-14.06.txt"
 target="_blank" onclick="return top.js.OpenExtLink(window,event,this)">Ferranti
Argus</a> computers survived in
service long enough to present serious maintenance problems. Clock
circuit hardware which has adopted the Unix time convention may also
be affected if 32-bit registers are used. While 32-bit CPUs may be
obsolete in desktop computers and servers by 2038, they may still
exist in microcontrollers and embedded circuits. For instance, when I
last checked in 1999, the Z80 processor is still available as an
embedded function within <a href="http://www.altera.com/"
 target="_blank" onclick="return top.js.OpenExtLink(window,event,this)">Altera</a>
programmable devices. Such embedded functions present a serious
maintenance problem for all rollover issues like the year 2038
problem, since the package part number and other markings usually
give no indication of the device's internal function. Also, I expect
we've already forgotten how many devices are running strange
mutations of embedded Microsoft Windows. I can recall encountering
some telephony devices and printers running Windows CE and NT under
the hood, just off the top of my head. And don't forget emulators
that allow older code (both applications and operating systems) to
run on newer platforms!</font></font></p>
<p style="font-family: utopia;" align="left"><font color="#000000">Many
Intel x86 platforms
have BIOS date issues as well. The Linux BIOS time utility <a
 href="http://freshmeat.net/projects/hwclock/" target="_blank"
 onclick="return top.js.OpenExtLink(window,event,this)">hwclock</a>
has issues around the critical second in 2038 too (<b><i>DO NOT try
this on a production system unless you REALLY know what you're
doing</i></b>):</font></p>
<p style="margin-left: 0.42in; font-family: utopia;"><font
 color="#000000">[root@alouette
root]# hwclock --set --date="1/18/2038 22:14:06"<br>
[root@alouette
root]# hwclock --set --date="1/18/2038 22:14:07"<br>
RTC_SET_TIME:
Invalid argument<br>
ioctl() to /dev/rtc to set the time
failed.<br>
[root@alouette root]# hwclock --set --date="1/18/2038
22:14:08"<br>
date: invalid date `1/18/2038 22:14:08'<br>
The date
command issued by hwclock returned unexpected results.<br>
The command
was:<br>
&nbsp; date --date="1/18/2038 22:14:08"
+seconds-into-epoch=%s</font></p>
<p style="font-family: utopia;" align="left"><font color="#000000">I
performed this test on
an
Intel Celeron laptop which has a Toshiba BIOS. Note that trying to
set the BIOS hardware to the "critical second" (relative to
my time zone) resulted in a different error than setting the BIOS to
<b><i>one second later</i></b> (although that failed too). Usually
Linux systems do not rely too heavily on the BIOS clock and will try
to synchronize themselves to an NTP server after boot anyway. Again I must
emphasize, do not play with the date on a production server! This
story may help illustrate why one should never try critical date
testing on production machines...</font></p>
<p style="font-family: utopia;" align="left"><font color="#000000">"Three
years ago,
I had several servers timed to a single (note I say single) NTP
located at a university that, unbeknownst to me, was&nbsp;checking
for the Unix equivalent of the Y2K bug that will occur in the year
2038. Well, perhaps the university didn't realize that businesses
such as mine actually rely on accurate data.&nbsp;During their test,
they advanced their real time clock to the year 2038,
and&nbsp;suddenly,
without warning, each of my log files started writing the year 2038
instead of 1999. This caused massive problems for systems across the
network. The lesson learned was that most NTP clients have the
ability to reference two or more stratums, writing the average of
difference to the software clock, and where the difference is
[significantly] out of sync, the client will either compensate to the
clock closest to the last known value or exit (1), leaving the local
clock(s) unchanged." - <a
 href="http://www.networkinformation.com/ip/ipindex/a/ntp.php"
 target="_blank" onclick="return top.js.OpenExtLink(window,event,this)">The
Importance of Choosing an Accurate NTP</a>
</font></p>
<p style="font-family: utopia;" align="left"><font color="#000000"><font
 color="#000000">I
believe the year 2038 problem will more likely result in air traffic
control disasters, life-support systems failure, and <a
 href="http://www.securityfocus.com/news/8016" target="_blank"
 onclick="return top.js.OpenExtLink(window,event,this)">power
grid meltdown</a> than the year
2000 problem. The year 2000 problems often involved higher-level
application programs, disrupting inventory control, credit card
payments, pension plans, and the like. The 2038 problem may well
cause more serious problems because it involves the basic system
timekeeping functions from which most other time and date information
is derived. Databases using 32-bit Unix time may survive through
2038, and care will have to be taken in these cases to avoid rollover
issues. Some problems related to the year 2038 have already started
to show themselves, as this quote from the Web site <a
 href="http://www.2038bug.com/" target="_blank"
 onclick="return top.js.OpenExtLink(window,event,this)">2038bug.com</a>
illustrates:</font></font></p>
<p style="margin-left: 0.42in; font-family: utopia;"><font
 color="#000000"><i><font color="#000000">The
first 2038 problems are already here. Many 32-bit programs calculate
time averages using <code>(t1 +
t2)/2</code>. It should be quite
obvious that this calculation fails when the time values pass 30
bits. The exact day can be calculated by making a small Unix C
program, as follows:</font></i></font></p>
<pre
 style="margin-left: 0.42in; margin-bottom: 0.2in; font-family: utopia;"><code><font
 color="#000000"><font color="#000000">echo 'long q=(1UL&lt;&lt;30);int main(){return puts(asctime(localtime(&amp;q)));};' &gt; x.c &amp;&amp; cc x.c &amp;&amp; ./a.out</font></font></code></pre>
<p style="margin-left: 0.42in; font-family: utopia;"><font
 color="#000000"><font color="#000000"><i>In other words,
on the 10th of January 2004 the occasional system will perform an
incorrect time calculation until its code is corrected. Thanks to Ray
Boucher for this observation.</i></font></font></p>
<p style="margin-left: 0.42in; font-family: utopia;"><font
 color="#000000"><i><font color="#000000">The
temporary solution is to replace all </font></i><code><i><font
 color="#000000">(t1
+ t2)/2</font></i></code><font color="#000000">
<i>with </i></font><code><font color="#000000"><i>(((long
long) t1 + t2) /</i> <i>2)</i></font></code><i><font color="#000000">(POSIX/SuS)
or </font></i><code><i><font color="#000000">(((double)
t1 + t2) / 2)</font></i></code><font color="#000000">
<i>(ANSI). (Note that using </i></font><code><i><font color="#000000">t1/2
+ t2/2</font></i></code><font color="#000000">
<i>gives a roundoff error.)</i></font></font></p>
<p style="margin-left: 0.00660002in; font-family: utopia;"><font
 color="#000000"><font color="#000000">Some
Unix vendors have already started to use a 64-bit signed time_t in
their operating systems to count the number of seconds since GMT
00:00:00, Thursday, January 1, 1970 C.E. Programs or databases with a
fixed field width should probably allocate at least 48 bits to
storing time values. 64-bit Unix time would be safe for the
indefinite future, as this variable won't overflow until 2**63 or
9,223,372,036,854,775,808 (over nine quintillion) seconds after the
beginning of the Unix epoch - corresponding to GMT 15:30:08, Sunday,
December 4, 292,277,026,596 C.E. This is a rather artificial and
arbitrary date, considering that it is several times the average
lifespan of a sun like our solar system's, the very same celestial
body by which we measure time. The sun is estimated at present to be
about four and a half billion years old, and it may last another five
billion years before running out of hydrogen and turning into a white
dwarf star.<br>
</font></font></p>
<p style="margin-left: 0.00660002in; font-family: utopia;"><font
 color="#000000"><font color="#000000">A recent example of the 2038
problem documented on <a
 href="http://en.wikipedia.org/wiki/Year_2038_problem">Wikipedia</a>:<br>
</font></font></p>
<div style="margin-left: 40px;"><span style="font-style: italic;">In
May, 2006, reports surfaced of an early Y2038 problem in the </span><a
 style="font-style: italic;"
 href="http://en.wikipedia.org/w/index.php?title=AOLServer&amp;action=edit"
 class="new" title="AOLServer">AOLServer</a><span
 style="font-style: italic;">
software. The software would specify that a database request should
"never" timeout by specifying a timeout date one billion seconds in the
future. One billion seconds after 21:27:28 on 12 May, 2006 is beyond
the 2038 cutoff date, so after this date, the timeout calculation
overflowed and calculated a timeout date that was actually in the past,
causing the software to crash.</span><sup id="_ref-1" class="reference"><a
 href="http://en.wikipedia.org/wiki/Year_2038_problem#_note-1" title=""></a></sup><br>
</div>
<p style="margin-left: 0.00660002in; font-family: utopia;"><font
 color="#000000"><font color="#000000"><br>
</font>
<b><a name="What_can_I_do_about_it"></a>What can I do about it?</b><font
 color="#000000"><br>
<br>
If
you are a programmer or a systems integrator who needs to know what
you can do to fix this problem, here is a checklist of my suggestions
(which come with no warranty or guarantee):</font></font></p>
<p style="margin-bottom: 0in; font-family: utopia;"><font
 color="#000000">Consider
testing your mission-critical code well ahead of time on a
non-production test platform set just before the critical date, or with
utilities such as the <a
 href="http://www.code-wizards.com/projects/libfaketime/index.html"
 target="_blank" onclick="return top.js.OpenExtLink(window,event,this)">FakeTime
Preload Library</a>. FTPL "...intercepts various system calls which
programs use to retrieve the current date and time. It can then report
faked dates and times (as specified by you, the user) to these
programs. This means you can modify the system time a program sees <i>without
changing the time system-wide</i>" [emphasis theirs].</font></p>
<p style="margin-bottom: 0in; font-family: utopia;"><font
 color="#000000">An
organization called The Open Group (formerly X/Open), which maintains
the Unix specification and trademark, has a number of <a
 href="http://www.rdg.opengroup.org/public/tech/base/year2000.html"
 target="_blank" onclick="return top.js.OpenExtLink(window,event,this)">programming
recommendations</a> which should be followed by developers to deal
with the year 2038 and other problematic dates. </font></p>
<p style="margin-bottom: 0in; font-family: utopia;"><font
 color="#000000">Also, see
this article regarding <a
 href="http://www.deepsky.com/%7Emerovech/millennium.html"
 target="_blank" onclick="return top.js.OpenExtLink(window,event,this)">Solutions
to the Year 2000 Problem</a> by my colleague <a
 href="mailto:smanley@nyx.net" target="_blank"
 onclick="return top.js.OpenExtLink(window,event,this)">Steve Manley</a>.
Many of his suggestions can be applied to the 2038 problem too. I would
also suggest this <a href="http://pw1.netcom.com/%7Erogermw/Y2038.html"
 target="_blank" onclick="return top.js.OpenExtLink(window,event,this)">very
concise and well-written essay</a> on the 2038 problem by a programmer
named Roger M. Wilcox.
</font></p>
<p style="margin-bottom: 0in; font-family: utopia;"><font
 color="#000000">If you
are working with Open Source code, this <a
 href="http://cr.yp.to/libtai.html" target="_blank"
 onclick="return top.js.OpenExtLink(window,event,this)">free library</a>
may be a useful reference for patching existing code for high-accuracy
longterm time calculation: "libtai is a library for storing and
manipulating dates and times. libtai supports two time scales: (1)
TAI64, covering a few hundred billion years with 1-second precision;
(2) TAI64NA, covering the same period with 1-<a
 href="http://whatis.techtarget.com/definition/0,,sid9_gci211614,00.html"
 target="_blank" onclick="return top.js.OpenExtLink(window,event,this)">attosecond</a>
precision. Both scales are defined in terms of TAI, the current
international real time standard." An attosecond, defined in U.S.
usage, is one quintillionth (10**18) of a second (it takes a very fast
stopwatch for a researcher to clock those pesky photons). This is the
kind of good timekeeping one might need for deep-space probes or
high-reliability systems. </font></p>
<p style="margin-bottom: 0in; font-family: utopia;"><font
 color="#000000">For more
general applications, just using large types for storing dates will do
the trick in most cases. For example, in GNU C, 64-bits (a "long long"
type) is sufficient to keep the time from rolling over for literally
geological eons (I can hear Carl Sagan in my head saying "beeeelions...
and beeeelions..."). This just means any executables the operating
systems runs will always get the correct time reported to them when
queried in the correct manner. It doesn't stop the executables
from having date issues of their own.</font></p>
<p style="font-family: utopia;"><font color="#000000">"The best way to
predict the future
is to engineer it." There will always be stuff we won't foresee, or
simply didn't know about. Even <a
 href="http://www.merlyn.demon.co.uk/critdate.htm" target="_blank"
 onclick="return top.js.OpenExtLink(window,event,this)">this most
exhaustive list of critical dates</a> by Dr. Stockton may miss some
critical dates -
perhaps you work with emerging, proprietary, or closed source code.
Check Dr. Stockton's list twice if you need to worry about "five-nines"
reliability: you'd be surprised how many issues there are just within
two centuries of date calculation. A lot of modern computers do a
considerable amount of work within these years, since it covers a
couple of recent human generations of calculable human demographics.
Software for genealogy, mortgage calculation, vital statistics, and
many other applications may need to frequently and reliably peer a
century or two forward or backward. </font></p>
<p style="font-family: utopia;"><font color="#000000">Good luck, and I
hope no ones flying
car
breaks down in 2038! :-)<br>
<br>
<b><a name="How_is_the_2038_problem_related_to_the_John_Titor_story"></a>How
is the 2038 problem related to
the John Titor story?</b><br>
<br>
If you are not familiar with the
name John Titor, I recommend you browse the site <a
 href="http://www.johntitor.com/" target="_blank"
 onclick="return top.js.OpenExtLink(window,event,this)">JohnTitor.com</a>.
I understand that my site's URL appears <a
 href="http://www.google.ca/search?hl=en&amp;q=site%3Ajohntitor.com+2038.html&amp;btnG=Search&amp;meta="
 target="_blank" onclick="return top.js.OpenExtLink(window,event,this)">quoted
a number of times</a> in the
discussion of this apparently transtemporal Internet celebrity. I
don't know John Titor, and I have never chatted with anyone on the
Internet purporting to be John Titor. The stories have not convinced
me so far that he has traveled from another time. I also have some
technical issues with his rather offhanded mention of the 2038
problem. Furthermore, John Titor has conveniently returned to his
time stream and can not answer email on the subject. Having said
that, I think it fair to say that I find John Titor's political
commentary insightful and thought-provoking, and I consider him a
performance artist <i>par excellence</i>.<br>
<br>
<b><a
 name="Where_can_I_find_more_information_about_it_and_other_date-related_bugs"></a>Where
can I find
more information about it and other date-related bugs?<br>
<br>
</b>Some
things to look for: <a
 href="http://www.merlyn.demon.co.uk/critdate.htm" target="_blank"
 onclick="return top.js.OpenExtLink(window,event,this)">http://www.merlyn.demon.co.uk/critdate.htm</a><br>
How
suggestions how to fix it:
<a href="http://www.exit109.com/%7Eghealton/y2k/yrexamples.html"
 target="_blank" onclick="return top.js.OpenExtLink(window,event,this)">http://www.exit109.com/~ghealton/y2k/yrexamples.html</a><u><br>
</u></font></p>
<p style="font-family: utopia;"><font color="#000000">More...<br>
<a href="http://pw2.netcom.com/%7Erogermw/Y2038.html" target="_blank"
 onclick="return top.js.OpenExtLink(window,event,this)">Roger
M. Wilcox's essay on the 2038
problem</a><br>
<a href="http://linuxfinances.info/info/unix2038.html" target="_blank"
 onclick="return top.js.OpenExtLink(window,event,this)">Christopher
Browne's 2038 problem
page</a><br>
"<a href="http://www.phpinsider.com/php/code/Date_Calc/">Date_Calc</a>
is a calendar class used to calculate and manipulate calendar dates and
retrieve dates in a calendar format. It does not rely on 32-bit system
date stamps, so you can display calendars and compare dates that date
pre 1970 and post 2038."<a
 href="http://www.phpinsider.com/php/code/Date_Calc/" target="_blank"
 onclick="return top.js.OpenExtLink(window,event,this)"></a><br>
<a href="http://www.silurian.com/gawp/fomg7.htm" target="_blank"
 onclick="return top.js.OpenExtLink(window,event,this)">Beware the year
2038! from Silurian Software</a><br>
<a href="http://www.codeguru.com/Cpp/Cpp/cpp_mfc/article.php/c775/"
 target="_blank" onclick="return top.js.OpenExtLink(window,event,this)"><span
 class="bodycopy"><font class="sectionhead">CGoodTime -- A Y2.038K-Safe
Replacement for CTime</font></span></a><br>
<a href="http://encyclopedia.thefreedictionary.com/Unix%20epoch"
 target="_blank" onclick="return top.js.OpenExtLink(window,event,this)">"Unix
Epoch"
definition</a><br>
<a href="http://www.precisioninfo.com/index.php?doc_id=59"
 target="_blank" onclick="return top.js.OpenExtLink(window,event,this)">Dates,
Time, &amp; Computing</a><br>
<a
 href="http://archives.hwg.org/hwg-techniques/200001052338.AAA08753@ck-sg.p.lodz.pl"
 target="_blank" onclick="return top.js.OpenExtLink(window,event,this)">JavaScript
and the year 2038</a>
</font></p>
<p style="font-family: utopia;"><font color="#000000"><br>
<br>
</font></p>
</body>
</html>

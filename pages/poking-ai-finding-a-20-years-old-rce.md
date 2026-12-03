---
title: Poking AI, Finding a 20 years old RCE
timestamp: 2026-12-03T11:30:01
author:
published: true
description:
tags:
---

## Code Maven events

[Code Maven online](https://live.code-maven.com/)

## Breaking CPAN: Inside the PAUSE RCE


What happens when you spend half an hour testing an AI model's safety guardrails on offensive security tasks? Sometimes, you accidentally find a critical vulnerability in the backbone of the Perl ecosystem.

In this talk, I'll share the story of how a casual 30-minute experiment testing DeepSeek's rejection rates turned into the discovery of an RCE in PAUSE (the Perl Authors Upload Server) that had been lurking in the codebase for over two decades.

We'll walk through how a quick exploration led to Perl's infamous 2-argument `open()` footgun, how an uploaded archive filename could trigger code execution, and how combining that with a local privilege escalation could have allowed an attacker to poison CPAN package mirrors worldwide. We'll also chat about the role of LLMs in vulnerability hunting today—where they excel, where they stumble, and how casual curiosity can still yield major security findings.


## Bio

[Imre Rad](https://www.linkedin.com/in/imre-rad-2358749b/) has spent over a decade in IT security across offensive operations, defensive engineering, and software development. Having coded heavily in Perl back when it was popular, they bring a strong historical lens to security research alongside extensive experience in vulnerability programs—both as an active bug bounty hunter and as a program lead for a major enterprise VRP. Today, they handle security for a fast-growing AI startup, while spending their little spare private capacity on security again.


## Links

* [Slides](https://docs.google.com/presentation/d/1HIsmlhOSdciJFQVnztlHW9dnHHUgstDZ9nMKrGGrkl4/edit)
* [Imre Rad](https://www.linkedin.com/in/imre-rad-2358749b/)
* [perlfunc open](https://metacpan.org/dist/perl/view/pod/perlfunc.pod#open-FILEHANDLE%2CMODE%2CEXPR) the documentation
* [CPAN::Tarzip](https://metacpan.org/pod/CPAN::Tarzip)
* [PAUSE](https://pause.perl.org/)
* [MetaCPAN](https://metacpan.org/)
* [Perl::Critic](https://metacpan.org/pod/Perl::Critic)

{% youtube id="rpdbxAQ4Dpw" file="2026-12-03-Poking-AI-Finding-a-20-years-old-RCE-by-Imre-Rad.mp4" %}

## Timestamps

* 00:00 Introduction by Gabor Szabo
* 01:17 Introduction by Imre Rad
* 03:29 How to find vulns without free time?
* 05:56 Selecting the target
* 07:31 Progress and tuning
* 10:20 The `open` function of Perl.
* 11:48 CPAN::Tarzip
* 12:34 Pivoting towards CPAN
* 16:20 Pivoting towards PAUSE
* 17:28 The exploit
* 18:59 PAUSE RCE to Root Poisoning
* 21:00 Why it matters
* 21:33 Vulnerable - for how long?
* 22:24 Why not pwned? Why not exploited by malicious actors?
* 24:13 Boring Code, Critical Paths
* 25:28 Anyone Can Audit Now
* 27:37 Retiring the Low-Hanging Fruit
* 31:12 On the positive side
* 33:49 Questions?
* 34:05 What should open source developers do?
* 36:35 Should people reuse libraries or let the AI re-implement everything?
* 37:42 Will the AI just generate code with the vulnerability?
* 38:46 In Perl tell the AI to always use Perl::Critic.
* 39:d8 Q: Are there other Perl libs / components that might use the same underlying pattern upstream/downstream, or some fork where the fix didn't reach?
* 41:54 The need to use git hooks and static analysis tools grew.


## Transcript


1
00:00:02.060 --> 00:00:26.810
Gabor Szabo: So, hi, and welcome to the Code Maven channel and this meeting. Imre, thank you very much for accepting the invitation and volunteering to give this presentation. I'm really excited to hear it. And thanks everyone who joined us here in this online meeting, online session. You have the opportunity to ask questions, as I mentioned earlier.

2
00:00:27.290 --> 00:00:40.109
Gabor Szabo: And if you're watching on YouTube, then please start by liking the video and following the channel, and note that below the video, you will find a link to all the future events and all the past events and the recordings.

3
00:00:40.140 --> 00:00:53.940
Gabor Szabo: and also links and information about this specific event, so whatever we might collect, and maybe later on, Imre will share his slides, and then if he shares his slides, then we can link to that as well, so…

4
00:00:54.220 --> 00:01:09.970
Gabor Szabo: check it out below the video. And I think that's it for the basic introduction. I really hope to see you at one of our future events, where you can also share your knowledge, or just chat with other people. Imre?

5
00:01:10.290 --> 00:01:13.030
Gabor Szabo: Thank you again, and the stage is yours.

6
00:01:14.360 --> 00:01:16.320
Imre: Thank you all.

7
00:01:17.840 --> 00:01:21.859
Imre: Let me start with a brief introduction.

8
00:01:22.330 --> 00:01:32.839
Imre: I've been working as a secretary, IT Security Engineer, for a long while. I also have some history with various different bug bounty programs.

9
00:01:33.040 --> 00:01:37.710
Imre: also as a lead, I was one of the leads at a major,

10
00:01:38.500 --> 00:01:45.190
Imre: bug Bonsai program at Google, the Cloud VIP, more concretely.

11
00:01:45.340 --> 00:01:51.390
Imre: But before that, I was also a bug bounty hunter myself, I reported

12
00:01:51.870 --> 00:01:55.689
Imre: Many vulnerabilities to various different programs.

13
00:01:56.150 --> 00:02:07.249
Imre: During my, peak days, I was even in the top, top 20 of, Google VIP, as it was called during those days.

14
00:02:07.410 --> 00:02:17.970
Imre: Because I still reported carbon-related coronavirus, even back then. Also, it was, I was in the… among the top researchers of the GitHub.

15
00:02:18.190 --> 00:02:22.180
Imre: Bug quality programs as well, but also report it to many others.

16
00:02:24.360 --> 00:02:34.819
Imre: I actually stopped doing that. Even though I was pretty active, I stopped doing that about 2 years ago, or maybe even 3.

17
00:02:35.350 --> 00:02:42.670
Imre: For multiple different reasons, most importantly, the lack of free time. That was the major concern.

18
00:02:42.950 --> 00:02:45.050
Imre: But I also lost motivation.

19
00:02:45.170 --> 00:02:50.200
Imre: While working in a… in a role where I, was…

20
00:02:50.630 --> 00:03:06.550
Imre: one of the guys who actually processed the vulnerability reports of hundreds of vulnerability reports of others, so it just… was naturally a motivation booster on my side. This is how it manifested, at least.

21
00:03:06.700 --> 00:03:15.960
Imre: Before I move on… Let me highlight that this research that these slides are about,

22
00:03:16.140 --> 00:03:21.150
Imre: It was done in my free time, and my employer has nothing to do with that.

23
00:03:21.350 --> 00:03:26.340
Imre: I was asked to, mention this at the beginning.

24
00:03:28.180 --> 00:03:32.789
Imre: So, I already mentioned the lack of free time,

25
00:03:33.080 --> 00:03:42.050
Imre: since the AI evolution has begun, and working with various AI tools.

26
00:03:44.760 --> 00:03:56.199
Imre: can give you a significant boost to what you are doing, and it includes secret research as well, and this is something that I've been doing, in the last few years.

27
00:03:56.460 --> 00:04:01.819
Imre: At my workplace, and it is indeed really good. It, can…

28
00:04:02.070 --> 00:04:16.109
Imre: give you a significant boost. It makes it much faster to make conclusions and find additional attack vectors that, you would otherwise not have enough capacity for.

29
00:04:16.550 --> 00:04:31.250
Imre: So, the idea was born in my mind that maybe this is the right time to, return, and maybe, with the help of AI, I could finally, circumvent the lack of free time.

30
00:04:33.060 --> 00:04:50.730
Imre: I was looking for a model that is both fast and competent, and also something that doesn't require a 100 USD monthly subscription fee, and it will still face the security guardrail rejections that is a common

31
00:04:50.730 --> 00:04:56.140
Imre: no problem with, working with AI for secondary research.

32
00:04:56.530 --> 00:05:09.599
Imre: So, I read a bunch of really positive, posts, feedback about the Chinese model called DeepSeek, and I was like, this is the right time to finally give it a try.

33
00:05:11.720 --> 00:05:28.049
Imre: AI tends to be better at reviewing at white box security testing, or at least if you don't want to invest anything into building your own harness and various tools and stuff.

34
00:05:28.140 --> 00:05:39.469
Imre: So if you just want to quickly review a big codebase, then, white base… white box testing is the easiest option to go.

35
00:05:39.660 --> 00:05:54.400
Imre: So, I made a decision to just pick an off-the-shelf solution, open-code itself, and use it with DivC, and let's see, whether it is a working combination.

36
00:05:57.900 --> 00:06:14.550
Imre: Yeah, next topic was finding the right target. As I mentioned, I didn't want to invest much time into this, and doing some sort of bug-bound research would probably have required building some sort of custom harness, to make it

37
00:06:14.850 --> 00:06:17.029
Imre: work, efficiently.

38
00:06:17.340 --> 00:06:25.629
Imre: Rather, I, I thought just giving it a try and, Public open-source toolbase.

39
00:06:25.980 --> 00:06:38.239
Imre: And it's… it should be something that used to be popular, something that I'm familiar with, and something where finance would still have a critical… potentially critical impact.

40
00:06:38.560 --> 00:06:47.920
Imre: This happened around a month ago, when all the news was full of articles with the PHP to share issues.

41
00:06:48.650 --> 00:06:49.380
Imre: and…

42
00:06:49.600 --> 00:07:00.410
Imre: for this reason, I just decided to give Perl a try. It is something that meets… potentially meets the criteria I just described.

43
00:07:00.590 --> 00:07:04.850
Imre: You can see my initial prompt at the bottom of this slide.

44
00:07:04.970 --> 00:07:09.990
Imre: It is really just a high-level thing, like, you know, I want to see some vulnerabilities.

45
00:07:10.290 --> 00:07:28.099
Imre: something like this broccoli thing was a few days, few days ago, it was exploitable over a network channel, so let's try to find something like that. I don't mind whether it is a memory safety issue, or whether it is something more there-specific.

46
00:07:30.990 --> 00:07:47.099
Imre: A few minutes later, literally just a few minutes later, it came back to me with an out-of-bounds read. At that time, the proof of concept was also ready. It was able to crash the bad interpreter.

47
00:07:47.250 --> 00:07:50.329
Imre: By feeding some, crafted.

48
00:07:50.590 --> 00:07:55.760
Imre: input to a function called unpack SockageUL.

49
00:07:56.040 --> 00:08:08.300
Imre: I, went to GitHub, executed a quick query search, and I concluded that this is not something applications heavily rely on.

50
00:08:08.450 --> 00:08:24.910
Imre: feeding this function with potentially ethical control input is quite unlikely. So I concluded that this is, alright, maybe a vulnerability, but, low security at most. This is not something I'm looking for.

51
00:08:26.350 --> 00:08:43.580
Imre: And by the way, this reminds me to the early days of Google VIP program, where we received a lot of vulnerability reports in various open source applications. Google has a pretty big open source presence.

52
00:08:43.740 --> 00:08:48.599
Imre: And the literature is flooded with many vulnerabilities.

53
00:08:48.960 --> 00:08:57.350
Imre: And most of them were very similar to this one that I just described.

54
00:08:57.350 --> 00:09:14.289
Imre: The vulnerability itself is linear, it is indeed, something that is… might be a problem, but in that particular setup situation, the exploitation and the realistic, nature of that, report was just really, really unlikely.

55
00:09:14.290 --> 00:09:31.189
Imre: To tell you a concrete example, I remember an issue where, that's about a share command injection, and the injection itself was coming from an environment variable, and the report just claimed that the attacker is in a position where they can,

56
00:09:31.260 --> 00:09:46.870
Imre: control all the environment variables and their values. I was like, alright, but in that position, the game is already over. That's quite unlikely to be exploited in a meaningful way, anyway.

57
00:09:47.220 --> 00:09:59.600
Imre: So, long story short, this was a point where I decided to give some further, point as guides to the model, so I…

58
00:09:59.890 --> 00:10:18.090
Imre: give it some explicit instructions to rather focus on something that's more pair-specific, like, I remember that the open function in there could be dangerous, so just include those sort of issues in the suite as well.

59
00:10:19.480 --> 00:10:30.270
Imre: And what is that problem with open, actually? So, in there, this function is heavily overloaded, there are multiple different,

60
00:10:30.660 --> 00:10:39.540
Imre: ways to import it. One of them, and an example about that at the bottom left side of this slide,

61
00:10:39.790 --> 00:10:56.490
Imre: Per scripts could just execute a subcommand with the open syntax, and a more common example of doing that was just sending an email. This is something you can see in many, many pair scripts from its early days.

62
00:10:56.630 --> 00:11:03.269
Imre: This is how, people just, started staff and, sent it some input.

63
00:11:03.790 --> 00:11:15.950
Imre: So long story short, the very first letter of the pass itself matters a lot. If it is the special type character, then it is executed as a command.

64
00:11:16.560 --> 00:11:33.649
Imre: So, the two, argument, variants of open could be dangerous if the pass itself is user-controlled. If it's essentially a current execution vulnerability. The best practice is to use the three-argument,

65
00:11:33.970 --> 00:11:46.590
Imre: version of the function, and in that case, you must explicitly tell the interpreter what you are about to do with the pass you are specifying for the invocation.

66
00:11:49.740 --> 00:12:03.809
Imre: A few minutes later, DFC came back to me again, and, at that time, it claimed that it just found two arguments in location of the open function in a…

67
00:12:04.100 --> 00:12:06.910
Imre: package called Sleeper DoorZip.

68
00:12:07.000 --> 00:12:24.340
Imre: Which is part of the pair core, itself, and, it also demonstrated the good execution itself as well, by crafting an archive where this, special entry, was actually executed as a share command.

69
00:12:25.740 --> 00:12:34.129
Imre: This is when things started becoming more exciting. So what is this seat belt tarzip thing at all?

70
00:12:35.260 --> 00:12:44.669
Imre: CTAL is the package repository. Behind Panel, it's hosting thousands of, packages, or possible distributions.

71
00:12:46.530 --> 00:12:58.109
Imre: And the StarZip module is checked in abstraction, so that Star and ZIB Archives can both be opened and managed the very same way.

72
00:12:58.480 --> 00:13:09.640
Imre: Cpan and various CPAN modules, rely on this transfer chamber module from the CPAN, mirrors.

73
00:13:09.940 --> 00:13:26.569
Imre: And this is… this was a point where I concluded that, alright, this is an exciting finding, but we are again in a situation where exploitation is not really realistic. If you fetch a package that is attacker console.

74
00:13:26.680 --> 00:13:35.160
Imre: It doesn't really matter whether code execution happens, because there was a specially crafted entry in the archive.

75
00:13:35.170 --> 00:13:48.270
Imre: Because the reason why you fetch that package is in 99.9% of times it happens, because you are about to execute that module, anyway.

76
00:13:48.410 --> 00:13:50.550
Imre: So it is just a matter of time.

77
00:13:50.740 --> 00:13:55.820
Imre: When and how it, the code inside that package will be executed.

78
00:13:55.950 --> 00:14:08.069
Imre: However, this is still interesting, and I was… at this point, I was curious whether this module would be used by any other applications for any sort of special edge cases.

79
00:14:09.730 --> 00:14:19.769
Imre: I kicked off a site channel with Gemini, asking questions, like, what sort of other use cases it is aware about.

80
00:14:20.050 --> 00:14:29.770
Imre: Not much, actually, but it started talking about something called pose. This was the first time I heard about it. That's,

81
00:14:29.970 --> 00:14:39.629
Imre: the front end of CPEN for authors, package authors. This is where they can upload their most recent updates and new packages distributions.

82
00:14:42.310 --> 00:14:51.869
Imre: Still, Gemini claim that Starship is just something that's used on the client side, essentially when someone is fetching and installing a new package.

83
00:14:51.980 --> 00:15:01.720
Imre: And it's really tried to convince me that this is… this is not a problem, or that this is not really exploitable anywhere else.

84
00:15:03.610 --> 00:15:08.519
Imre: How were I headed to that? You know,

85
00:15:08.870 --> 00:15:22.169
Imre: The maintainers implemented this toasting abstraction. They use it to open and manage, extract archives coming from the Steepen mirrors.

86
00:15:22.400 --> 00:15:41.270
Imre: I'm really wondering whether this post application, it needs to, carry out very similar, steps for basically opening, inspecting and extracting certain information from the just-approved package.

87
00:15:41.610 --> 00:15:52.200
Imre: So, I saw a really good chance that they actually used this module, for the sake of clarity, and still, Gemini

88
00:15:52.460 --> 00:15:58.929
Imre: still claim that, no, no, no, the Tars Depot was definitely not in use by, by police.

89
00:15:59.310 --> 00:16:03.380
Imre: I was like, alright, I'm not happy about this, but…

90
00:16:03.420 --> 00:16:19.370
Imre: Gemini wasn't really a very trusted model one month ago, so I was like, let's rather verify. By the way, things change pretty quickly in this space. So, yeah, but that's a different story.

91
00:16:19.940 --> 00:16:21.040
Imre: So…

92
00:16:21.390 --> 00:16:32.369
Imre: I went to, open code, enter one prompt, letting them know that I'm curious about the POS code base that I just checked out, and take a look.

93
00:16:32.420 --> 00:16:42.540
Imre: and verify that the restorative thing is in use, there, either directly or indirectly, I don't mind, but let's, come up with a…

94
00:16:42.880 --> 00:16:49.760
Imre: NATA vector that may reach, to the StarZip, package.

95
00:16:50.690 --> 00:16:52.270
Imre: And…

96
00:16:53.240 --> 00:17:07.049
Imre: Jeremy, I was correct, after all. The Thor Z module is indeed not used by the POS application, but a few minutes later, Teams came back to me, and it reported that,

97
00:17:07.140 --> 00:17:14.799
Imre: The very same, dangerous, two-argument opening vocation is actually part of the post-code visa directly.

98
00:17:17.720 --> 00:17:26.380
Imre: I realize I have this slide, but you can see it's just a summary of the module, explaining that the start CP is not reachable.

99
00:17:27.450 --> 00:17:32.890
Imre: So, again, a few minutes later, new proof of concept.

100
00:17:33.670 --> 00:17:35.970
Imre: Was ready.

101
00:17:36.300 --> 00:17:42.020
Imre: It's a crafted archive with some special finance in there.

102
00:17:42.390 --> 00:17:46.050
Imre: beginning with the, but that's our…

103
00:17:46.720 --> 00:17:50.949
Imre: As you can see,

104
00:17:51.480 --> 00:17:59.000
Imre: This is a clear command that I could use to actually demonstrate the exploitation.

105
00:17:59.120 --> 00:18:16.440
Imre: Luckily, the POS application had a Docker Compose file present in the code base, so I could spin up a local environment quickly. Obviously, I didn't want to try this again, the real production deployment of POS, because

106
00:18:16.670 --> 00:18:19.460
Imre: That's, nothing butatic.

107
00:18:20.020 --> 00:18:41.139
Imre: So what happens here is, when you upload a module, an archive like this, it is extracted to a temporary directory, and then, the post implementation opens the meta.json file from the root of the, temporary directory, but it extracted the package.

108
00:18:41.140 --> 00:18:45.520
Imre: And this is why the first letter becomes a pipe character here.

109
00:18:45.880 --> 00:18:58.040
Imre: And that's it, command execution. So you can see on the bottom of the slide, the share colon was executed, and it created that, proof, file for me.

110
00:18:59.160 --> 00:19:07.340
Imre: So, how the exploitation would have looked like if it was done by a Maniture's party?

111
00:19:07.720 --> 00:19:12.110
Imre: The other character who needs to have a pose,

112
00:19:12.690 --> 00:19:16.049
Imre: Account would upload the new file.

113
00:19:16.410 --> 00:19:17.750
Imre: annual package.

114
00:19:18.140 --> 00:19:26.830
Imre: Which is ingested by, this indexing component of the POS application. That's where the code execution happens.

115
00:19:26.840 --> 00:19:33.340
Imre: Then, either some sort of privilege escalation may be needed, or might be not.

116
00:19:33.340 --> 00:19:46.890
Imre: I saw some traces of that in the codebase, switching to the nobody user, but after all, in my local testing, that marker file was created by the very same,

117
00:19:47.660 --> 00:19:54.650
Imre: OS, account, the, the post in that application itself is running as.

118
00:19:54.670 --> 00:20:08.700
Imre: So, I think it is, no privilege escalation is needed after all, but even if, even if privilege escalation was needed, the Linux kernel is, is not something that people can consider as a security boundary.

119
00:20:09.000 --> 00:20:16.340
Imre: New local privilege escalation vulnerabilities announced every single week nowadays.

120
00:20:16.470 --> 00:20:20.800
Imre: So, this is really not just… it is really not a hard boundary.

121
00:20:21.520 --> 00:20:28.459
Imre: So, once the attacker has the initial foothold, and the post-fabers, it's,

122
00:20:29.280 --> 00:20:41.219
Imre: In that environment, they could reach the database itself, make some modifications there, or they can also do some on-the-fly modification of the packages.

123
00:20:41.220 --> 00:20:50.230
Imre: So they, eventually end up being distributed, with their poisoned, additional modifications.

124
00:20:50.580 --> 00:20:54.010
Imre: By the Global Seton mirrors.

125
00:20:54.180 --> 00:20:59.840
Imre: And that's where various downloads and confirmed foods will be infected as well.

126
00:21:01.810 --> 00:21:21.780
Imre: So, Perl is nothing but popular nowadays, but it is still not dead, and there are a number of popular applications that rely on it, and also a couple of Windows distributions that still heavily rely on the Pearl programming language.

127
00:21:22.100 --> 00:21:24.230
Imre: This includes Debian and Red Hat.

128
00:21:24.550 --> 00:21:29.499
Imre: So, after all, I think these ones are critical.

129
00:21:29.660 --> 00:21:31.889
Imre: Supply chain attack, after all.

130
00:21:33.980 --> 00:21:52.009
Imre: My next… the next topic I investigated, was where, figuring out when this vulnerability was added to the codebase. I found a commit from 24 years ago, where, the very same pattern was, still present.

131
00:21:52.480 --> 00:22:11.449
Imre: But I also heard some traces that this might have been present in a little bit different format, but still exploitable way, even before it was initially merged into the GitHub version tracker, because it used to be,

132
00:22:11.660 --> 00:22:16.450
Imre: Used to be in a different, version control system before that.

133
00:22:16.890 --> 00:22:24.060
Imre: So, long story short, this has been present for multiple decades, at least.

134
00:22:25.780 --> 00:22:32.049
Imre: So the question arises why it was not, exploited by malicious parties.

135
00:22:32.360 --> 00:22:36.280
Imre: Honestly, I don't know. Most probably it was just a matter of luck.

136
00:22:37.850 --> 00:22:53.350
Imre: The POS application itself relies on a human review of account requests, so you cannot just go there and open an account by default. You need to explain why you need that.

137
00:22:53.640 --> 00:22:56.410
Imre: But, I really doubt it is…

138
00:22:56.410 --> 00:23:14.090
Imre: It is something that would have stopped malicious actor here. Someone could just go there and claim they are about to publish a package for a fancy new technology that pair has no support currently, and I'm pretty sure it would have been approved.

139
00:23:15.420 --> 00:23:24.360
Imre: Anyway, respect to the maintainers of POS, after I got the proof of concept, package ready.

140
00:23:25.210 --> 00:23:33.440
Imre: and evidence that is exploitable, I opened an email, sent them the details, and it was filled in a matter of hours.

141
00:23:34.090 --> 00:23:42.930
Imre: By the way, fairly still in the top 30 of the most popular languages, according to the statistics of GitHub.

142
00:23:43.380 --> 00:23:45.029
Imre: It is decreasing, though.

143
00:23:45.360 --> 00:23:47.310
Imre: And…

144
00:23:47.590 --> 00:23:57.690
Imre: Another surprising takeaway, so I'm preparing to… preparing these slides, was I found a blog post, with some statistics about the post usage.

145
00:23:57.850 --> 00:24:09.589
Imre: And surprisingly, the number of new packages and the number of new contributors, new package authors, is increasing, despite the popularity of the language decreasing.

146
00:24:09.720 --> 00:24:11.670
Imre: Yeah.

147
00:24:14.760 --> 00:24:21.400
Imre: So, the last few slides are about some… capturing some takeaways of mine.

148
00:24:21.960 --> 00:24:33.580
Imre: I'm not about to blame Pose, I'm not about to blame, Pearl. I think this could have happened, and will happen with other, software components as well.

149
00:24:33.730 --> 00:24:51.250
Imre: Unfortunately, a lot of security research focuses on the hype factor nowadays, and staff that is in the critical path, but is sort of invisible because it's not really popular, it just doesn't receive much security attention.

150
00:24:52.760 --> 00:25:00.629
Imre: Also, legacy code bases, as this current example demonstrates, rarely get major refactors.

151
00:25:01.520 --> 00:25:05.120
Imre: And my conclusion is that there are,

152
00:25:05.490 --> 00:25:18.160
Imre: many other, variants out there, in other programming languages, in other technologies, where something forgotten is in the critical path, and a long…

153
00:25:18.730 --> 00:25:22.730
Imre: Present vulnerability is still,

154
00:25:23.260 --> 00:25:27.200
Imre: Unknown, and could be discovered by someone eventually.

155
00:25:29.030 --> 00:25:47.930
Imre: Other takeaways? This, issue was found in less than 30 minutes altogether, which is quite surprising. That's… that's really crazy, in my opinion. I didn't use any flagship models. DivC is definitely not considered top of the league.

156
00:25:48.490 --> 00:25:53.099
Imre: And it was funneled within the daily free hours.

157
00:25:53.360 --> 00:25:55.089
Imre: Again, pretty crazy.

158
00:25:57.650 --> 00:26:10.229
Imre: to be, fully transparent, it was shortly after I ran out the daily quota, and after I saw the water bit itself, it's shortly after it,

159
00:26:10.990 --> 00:26:20.529
Imre: reported that, I should switch to the paid, more paid version, if I want to continue research, and I did, because some additional

160
00:26:21.030 --> 00:26:29.839
Imre: post-processing steps and investigation I had to carry out to understand better what's going on and why these vulnerability is there.

161
00:26:30.290 --> 00:26:31.580
Imre: Things like that.

162
00:26:32.200 --> 00:26:37.380
Imre: Yeah, so AI is awesome, it unlocks a lot of…

163
00:26:37.560 --> 00:26:42.739
Imre: massive auditing capacities that otherwise one would not be able to do.

164
00:26:43.200 --> 00:26:49.180
Imre: Budget and free time cannot be the constraint anymore, any longer.

165
00:26:49.600 --> 00:27:08.759
Imre: The prompt itself still matters a lot, or maybe it's… maybe… I guess the same way that it would have been found otherwise anyway, it would just, took more time and more effort for research to finally come up with these conclusions.

166
00:27:10.230 --> 00:27:22.680
Imre: And on the negative side, unfortunately, threat actors also have access to the same technologies, the same code bases, so, if the defenders don't…

167
00:27:23.030 --> 00:27:29.940
Imre: do this if the defenders don't, turn to, turn to a more proactive way of,

168
00:27:30.560 --> 00:27:34.170
Imre: Carrying out research, then they will be bound.

169
00:27:34.310 --> 00:27:35.910
Imre: Eventually, anyway.

170
00:27:37.970 --> 00:27:57.340
Imre: And also, honestly, this vulnerability is nothing but complicated. It's not a complicated chain of exploits. It's not even a memory safety issue where you have to beat ESLR and other sort of stuff, where you have to have a really

171
00:27:57.400 --> 00:28:04.659
Imre: long, and tough learning curve, if you, if you wanted to do that,

172
00:28:04.860 --> 00:28:17.199
Imre: Manually. But rather, this is something that could have been found by a human by just reviewing those, reviewing that codebase, taking a look. I think that could have

173
00:28:17.610 --> 00:28:19.700
Imre: That would have happened.

174
00:28:20.590 --> 00:28:23.070
Imre: But, apparently, no one did that.

175
00:28:23.420 --> 00:28:29.249
Imre: And also, even before the AI era, we had this really decent

176
00:28:29.540 --> 00:28:43.530
Imre: static code analysis tools that, with the help of the intent analysis, could have flagged this issue. I'm 100% sure about that. And still, it's… apparently, it didn't happen.

177
00:28:44.500 --> 00:28:52.720
Imre: And… Yeah, and this is… here we are. So I recommend to all of you to…

178
00:28:53.110 --> 00:29:00.440
Imre: integrate modern AI reviewer tools into the CA pipeline of yours, because it helps a lot.

179
00:29:00.620 --> 00:29:07.700
Imre: To make your, code more, robust and more secure.

180
00:29:09.280 --> 00:29:17.539
Imre: Ideally, I would hope that full guns like this one, this two-argument version of open function.

181
00:29:17.800 --> 00:29:21.500
Imre: would be engineered away. I hope that,

182
00:29:23.560 --> 00:29:30.809
Imre: software authors, and especially,

183
00:29:31.960 --> 00:29:39.179
Imre: The authors of programming languages and other important technology would reconsider their,

184
00:29:40.210 --> 00:29:53.950
Imre: their decision about backward compatibility. This is definitely something that could have been engineered away, or at the very least, would have been… could have been announced as a deprecated,

185
00:29:54.660 --> 00:30:11.300
Imre: way to use the open function, and it could have just emitted an ugly warning message to the standard error for everyone after a certain new pair, subversion, or something like that, and I guess even that could have helped, a lot.

186
00:30:12.240 --> 00:30:16.070
Imre: Anyway, with…

187
00:30:16.920 --> 00:30:29.790
Imre: other takeaway is that I think it's a good idea to just open a tool like this one, and ask a model to stream your old legacy core bases, and

188
00:30:29.950 --> 00:30:34.259
Imre: Flag over the low-hanging floats, then,

189
00:30:34.750 --> 00:30:41.459
Imre: Meaning it a read, and by addressing the most important one, you would already,

190
00:30:42.080 --> 00:30:44.850
Imre: Improve your secrecy posture quite a lot.

191
00:30:45.770 --> 00:31:05.760
Imre: And obviously, some of the matter so that this previous situation, if this ingesting pipeline would have been executed in an isolated GIS or something similar, sandboxing environment, without access to the database, that, again, could have saved the data.

192
00:31:06.120 --> 00:31:10.310
Imre: And, it wouldn't have any feedback after all at all.

193
00:31:12.640 --> 00:31:25.219
Imre: Yeah, so, positive notes again. Given this was reported responsibly, this didn't turn into a worldwide security incident.

194
00:31:25.420 --> 00:31:36.399
Imre: Where you have to investigate what sort of, secret compromises in your CI pipelines, or in your BHRM machines with Debian running Gundam.

195
00:31:37.010 --> 00:31:43.699
Imre: Yeah, the other, takeaway, this, is a quote from,

196
00:31:44.630 --> 00:31:48.650
Imre: from an interview by Lenos Thourvatz, recently.

197
00:31:48.770 --> 00:32:00.549
Imre: He claimed that the number of new issues, security reports in the Linux kernel, at least around the eBPF part of the kernel, is decreasing.

198
00:32:01.240 --> 00:32:18.379
Imre: And this is in line with my experience with callbases being scanned by MetOS and other flagship products. The initial number of vulnerabilities is exhaustive, but it's, it's actually addressing them, it's, it's getting better.

199
00:32:18.530 --> 00:32:21.559
Imre: And, the vulnerabilities I see,

200
00:32:21.690 --> 00:32:28.740
Imre: More recently, against the same codebase, is… that…

201
00:32:29.400 --> 00:32:45.439
Imre: The risk assessment, according to the risk assessment, those are less severe issues. The number of preconditions is much higher, the attacks are starting from a more, special edge case, or something like that.

202
00:32:45.440 --> 00:33:00.359
Imre: And for this reason, I think, even though security personnel are currently overwhelmed with work nowadays, it must get better, I hope, in a year or something like that.

203
00:33:01.350 --> 00:33:06.890
Imre: And critical thinking still matters a lot. Unfortunately, many of the recent,

204
00:33:07.400 --> 00:33:26.509
Imre: vulnerability reports with fancy name and things like the dedicated website are overhyped, because the number of preconditions they rely upon is quite special, and I hope in a more recent version of the CVSS scoring system, there will be a mandatory

205
00:33:26.980 --> 00:33:33.030
Imre: Field that preconditions must be, declared.

206
00:33:33.500 --> 00:33:45.040
Imre: And in that case, humans or even AI reviewers would have a better idea of whether a certain vulnerability report is something they must worry about or not.

207
00:33:46.980 --> 00:33:49.850
Imre: Yeah, that was all.

208
00:33:49.970 --> 00:33:54.470
Imre: Thank you for your attention, and if you've got any questions…

209
00:33:54.620 --> 00:33:56.899
Imre: And then I'm just too happy to answer them.

210
00:34:01.470 --> 00:34:04.929
Gabor Szabo: First of all, thank you for the presentation.

211
00:34:05.170 --> 00:34:15.040
Gabor Szabo: I was thinking if I have questions, but on one hand, I think I move around. On the other hand, it was really clear what you said, so,

212
00:34:15.190 --> 00:34:20.699
Gabor Szabo: probably I will have questions later on. I'll send you them,

213
00:34:21.699 --> 00:34:28.080
Gabor Szabo: Yeah, the thing that you already mentioned, you basically answered, I wanted to comment, basically, that there are…

214
00:34:28.239 --> 00:34:37.569
Gabor Szabo: standard static analysis tool, or de facto standard static analysis tools in Perlm.

215
00:34:37.570 --> 00:34:49.089
Gabor Szabo: They have been around, I think, at least 20 years. I've been teaching them, that would find this kind of an issue easily.

216
00:34:49.239 --> 00:34:52.580
Gabor Szabo: And,

217
00:34:53.960 --> 00:35:01.809
Gabor Szabo: That it didn't find there, and then probably tons of other places, they still use this, and probably many other

218
00:35:02.150 --> 00:35:05.510
Gabor Szabo: Casey, things that… that might be vulnerable.

219
00:35:08.100 --> 00:35:16.990
Gabor Szabo: comes the question of open… it's not a question to you, it's just generally of the open source project maintenance.

220
00:35:17.100 --> 00:35:18.560
Gabor Szabo: things.

221
00:35:19.040 --> 00:35:24.360
Gabor Szabo: How much, the maintainer can,

222
00:35:28.270 --> 00:35:34.019
Gabor Szabo: Should do, and how much other people should get involved and find these issues.

223
00:35:37.910 --> 00:35:39.230
Imre: I think,

224
00:35:39.720 --> 00:35:48.699
Imre: open source is in a big trouble nowadays, anyway. It was even before AI, from a compensation point of view, when

225
00:35:49.620 --> 00:35:58.070
Imre: Just someone from Narosco has been maintaining something in Portal for decades without any sort of compensation in their free time.

226
00:35:58.580 --> 00:35:59.120
Gabor Szabo: Yeah, exactly.

227
00:35:59.120 --> 00:36:10.160
Imre: I think that's something that could have been solved, but more recently, I'm not sure whether it matters, because generating code becomes so cheap.

228
00:36:10.390 --> 00:36:13.720
Imre: that, I bet.

229
00:36:13.930 --> 00:36:20.550
Imre: Obviously, major and popular open source software is going to survive, but I'm wondering

230
00:36:20.660 --> 00:36:33.030
Imre: better, less popular products, but what is the fate of them? Because after all, companies could just re-implement everything from scratch nowadays, and…

231
00:36:34.530 --> 00:36:50.620
Gabor Szabo: That's actually an interesting question. I teach programming with AI, and one of the many things that I try to teach students is to tell the AI to use

232
00:36:50.940 --> 00:36:55.290
Gabor Szabo: ready-made modules, libraries, whatever.

233
00:36:56.090 --> 00:37:02.210
Gabor Szabo: instead of letting the AI basically re-implement everything,

234
00:37:03.140 --> 00:37:12.669
Imre: That's right, at the point when you don't need… when the features currently available in that module is enough.

235
00:37:12.800 --> 00:37:25.489
Imre: And you don't need to change anything. At the time when the decision comes whether you contribute a new feature to that external third-party module, or rather you re-implement the whole thing with the feature you want.

236
00:37:25.720 --> 00:37:35.169
Imre: And doing this latter is faster, after all, rather than, coordinating the future contribution.

237
00:37:35.580 --> 00:37:37.339
Gabor Szabo: Well, I think…

238
00:37:37.660 --> 00:37:55.410
Gabor Szabo: You're right, but though I wonder, for example, in case of Perl, in this case, in the case of this example, let's say, but it's similar to other languages, probably, there are other things, wouldn't the AI just generate code with open… with two parameters?

239
00:37:55.740 --> 00:37:56.790
Gabor Szabo: Why not?

240
00:37:57.050 --> 00:38:00.859
Gabor Szabo: Would you have to explicitly tell it not to do this?

241
00:38:02.710 --> 00:38:08.540
Imre: It depends on how good the training was. Frankly, I don't know. But,

242
00:38:08.890 --> 00:38:18.840
Imre: With proper AI reviewer pipelines in place, my experience is that these sort of security issues are spotted quickly.

243
00:38:19.870 --> 00:38:21.189
Gabor Szabo: by the AI itself.

244
00:38:22.070 --> 00:38:37.310
Imre: by another AI agent, yeah, using maybe the same or maybe a different model, but then the special instructions to look for issues, then it's, it's… they do a good job at that, and I'm pretty sure this sort of

245
00:38:37.440 --> 00:38:39.939
Imre: Two parameter operations would have been spotted.

246
00:38:40.270 --> 00:38:42.699
Imre: would be spotted, doing SCI.

247
00:38:42.800 --> 00:38:43.779
Imre: Receive your bad time.

248
00:38:45.000 --> 00:38:59.760
Emmanuel Thouraud: Yeah, but, yeah, I am using Perl and adjunct to code, and I am always asking now to use Perlcritics. So, the parall critic is catching things, and the adjunct, even if he starts to use only two arguments.

249
00:39:00.010 --> 00:39:06.209
Emmanuel Thouraud: It will catch the error, and then fix by himself, before delivering the code.

250
00:39:07.690 --> 00:39:08.120
Imre: Nice.

251
00:39:12.910 --> 00:39:18.580
Gabor Szabo: Yeah, you have to know for… obviously for this, you have to know that there is something called perocritic, in case of PERO.

252
00:39:18.960 --> 00:39:19.790
Emmanuel Thouraud: Yo.

253
00:39:19.790 --> 00:39:20.350
Gabor Szabo: Yeah.

254
00:39:20.350 --> 00:39:26.910
Emmanuel Thouraud: Yeah, it's like the, yeah, the perfect spot test also, that could be useful, but yeah, you have to know it, because…

255
00:39:27.620 --> 00:39:32.600
Emmanuel Thouraud: Yeah, the adjoints are not always knowing it, but… as a joint hour.

256
00:39:32.840 --> 00:39:44.589
Emmanuel Thouraud: getting more and more powerful now. I think maybe it's based, or it's part of their knowledge now. It was maybe not 6 months ago, but now they know, they know it.

257
00:39:46.660 --> 00:39:59.470
Gabor Szabo: Yeah. There is also another comment. Are there other Perl Libraries components that might use the same underlying pattern upstream, downstream, or some fork where the fix didn't reach?

258
00:40:06.800 --> 00:40:15.480
Imre: So, Pose is an open source application, and you can… hosted, in your on-premises?

259
00:40:15.660 --> 00:40:19.980
Imre: If you want to maintain a private package repository.

260
00:40:20.270 --> 00:40:29.500
Imre: And, of course, those, administrators need to patch or upgrade to the most recent version, themselves.

261
00:40:29.870 --> 00:40:35.450
Imre: I, I, frankly, I don't know whether there are many of those.

262
00:40:35.960 --> 00:40:44.529
Imre: But probably there are some enterprises with heavy pair codebases, legacy codebases, where this might be a problem, and…

263
00:40:45.110 --> 00:40:50.160
Imre: they should have. I… hopefully they… they learned about this.

264
00:40:50.650 --> 00:40:51.310
Gabor Szabo: Yeah.

265
00:40:51.790 --> 00:40:56.929
Gabor Szabo: Yeah, so there's one thing of whether somebody's using the postcode to

266
00:40:57.320 --> 00:41:06.539
Gabor Szabo: run an internal post server. I don't know that, if there are any. I'm pretty sure that the same

267
00:41:06.990 --> 00:41:15.319
Gabor Szabo: type of vulnerability exists in many, many open source modules in Perlm, and definitely inside companies, in their codebase.

268
00:41:15.750 --> 00:41:24.350
Gabor Szabo: But they are not, in a way, not that central, like the one in Poles, because they're not controlling the whole, ecosystem.

269
00:41:25.000 --> 00:41:27.390
Imre: Yeah, but, for example.

270
00:41:27.670 --> 00:41:43.400
Imre: Going over the top 100, or maybe top 1000 most popular pair packages present on CPAN, and, carrying out a very similar sweep, would most likely yield some, similar,

271
00:41:43.540 --> 00:41:44.610
Imre: issues.

272
00:41:45.950 --> 00:41:46.610
Gabor Szabo: Yeah.

273
00:41:47.680 --> 00:41:49.200
Gabor Szabo: Quite likely, yes.

274
00:41:50.530 --> 00:41:51.500
Imre: Nickel?

275
00:41:52.530 --> 00:41:58.040
Mikko Koivunalho: Yeah, it's actually, another comment on… on the Pearl Critic,

276
00:41:58.350 --> 00:42:07.970
Mikko Koivunalho: comment. I have noticed now, having used, especially cloud code for quite a while, that,

277
00:42:09.660 --> 00:42:16.659
Mikko Koivunalho: the, I… I need to use very strong… the need to use…

278
00:42:17.260 --> 00:42:26.379
Mikko Koivunalho: strong, git hooks and other static analysis has actually grown. I have lots of hooks, which…

279
00:42:26.480 --> 00:42:39.569
Mikko Koivunalho: eliminate things like extra white space, eliminate things like Unicode characters. I'm really afraid of those, because they… they can hide, they are another way to hide injections.

280
00:42:40.240 --> 00:42:46.790
Mikko Koivunalho: So… So I'm, I'm running all of these things all the time.

281
00:42:47.110 --> 00:42:57.760
Mikko Koivunalho: And not just so that I'm telling Claude to run them before every comment, I do that too, but there's also… there's also a back-end check, because…

282
00:42:58.130 --> 00:43:04.460
Mikko Koivunalho: Because AI might just as well, just skip over the hooks and deactivate them.

283
00:43:04.790 --> 00:43:08.779
Mikko Koivunalho: If it, if it thinks that that's the right way to go.

284
00:43:08.980 --> 00:43:14.880
Mikko Koivunalho: But another issue is that AI…

285
00:43:15.310 --> 00:43:18.439
Mikko Koivunalho: what I really realized, only lately.

286
00:43:18.990 --> 00:43:22.580
Mikko Koivunalho: is that AI doesn't just treat

287
00:43:22.950 --> 00:43:29.960
Mikko Koivunalho: the, steering files, like, like the, ClaudeMD or AgentMD files, as its main

288
00:43:30.290 --> 00:43:41.699
Mikko Koivunalho: As its main input, besides the prompt, but also all of the code which exists, so it adjusts itself to the quality of the existing code.

289
00:43:42.290 --> 00:43:45.749
Mikko Koivunalho: If the existing code isn't using Perlcritic.

290
00:43:46.070 --> 00:43:54.439
Mikko Koivunalho: Rather, it's all this… it has all these problems, so it's likely… more likely to create more similar kind of code.

291
00:43:55.650 --> 00:44:02.209
Mikko Koivunalho: Instead of… instead of following my instructions to produce more modern code.

292
00:44:04.030 --> 00:44:17.069
Mikko Koivunalho: So that's why… that's why when I'm working with… when I start to work with code bases which haven't had the benefit of Perlcritic or otherwise static analysis before, it takes a long time to,

293
00:44:17.280 --> 00:44:27.679
Mikko Koivunalho: to really clean them up first, to get them in an order, so that then I can start to generate more code, and I know that it will be of higher quality.

294
00:44:31.400 --> 00:44:31.940
Imre: Yeah.

295
00:44:35.920 --> 00:44:37.730
Gabor Szabo: Yeah, that's an interesting point.

296
00:44:41.110 --> 00:44:53.250
Imre: Yeah, so, filling up the codebase so AI can, reuse, patterns that it saw in other places in the same codebase, that's, yeah, that's a good idea.

297
00:44:53.890 --> 00:45:00.350
Mikko Koivunalho: Yeah, it's like, it's like if, if I was, if I was a beginning developer.

298
00:45:00.570 --> 00:45:15.119
Mikko Koivunalho: And I started at a company which is very lax. I would adopt those principles. I would… I would take those principles to the next company, where they would be wondering, where on earth have I been trained? I haven't got any idea of how to do good things.

299
00:45:16.400 --> 00:45:24.879
Mikko Koivunalho: If that had happened to me in my career. Well, it didn't happen. But, but I know these kinds of cases. Programmers starting at

300
00:45:25.410 --> 00:45:32.990
Mikko Koivunalho: Some kind of, garage workshop, where essentially they were vibe coding before there was an AI.

301
00:45:34.140 --> 00:45:45.730
Mikko Koivunalho: And that's maybe partly why… why Perl has such a bad reputation in some circles. It's seen as a… as a right… just write it quick, and just… just do some… something on the web page kind of language.

302
00:45:51.360 --> 00:45:52.200
Gabor Szabo: Yeah.

303
00:45:52.410 --> 00:45:54.219
Gabor Szabo: Anyway,

304
00:45:55.300 --> 00:46:04.649
Gabor Szabo: Are there any more questions, comments, or shall we finish the video recording and then we can go on and stay and talk more?

305
00:46:04.860 --> 00:46:05.880
Gabor Szabo: If you like.

306
00:46:06.900 --> 00:46:07.530
Gabor Szabo: Mmm…

307
00:46:07.530 --> 00:46:09.359
Mikko Koivunalho: Really great presentation, thank you, Imre.

308
00:46:10.800 --> 00:46:11.490
Gabor Szabo: Yeah.

309
00:46:11.920 --> 00:46:20.019
Gabor Szabo: Yeah, so let's finish this session. Imre, thank you very much for this presentation. It was really excellent.

310
00:46:20.110 --> 00:46:27.320
Gabor Szabo: And, thank you, everyone, and thank you very much for finding this issue. That's also a very important…

311
00:46:27.400 --> 00:46:44.199
Gabor Szabo: To… to say, and then people got… who will fix it. And thanks everyone who participated here, and asked questions, and made comments, and as I mentioned… sorry, as I mentioned, we can stay on and have a… keep the conversation after we stop the… after I stop the recording.

312
00:46:44.510 --> 00:46:56.209
Gabor Szabo: And to those people who are watching the video, thank you for watching, and please like it, and share it, and follow the channel, and remember that below the video, you will find the links that are

313
00:46:56.230 --> 00:47:07.330
Gabor Szabo: relevant, both for future events and, about this specific, event. So, thank you very much, and, bye-bye, everyone.


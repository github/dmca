Before disabling any content in relation to this takedown notice, GitHub
- contacted the owners of the affected repositories to give them an opportunity to [make changes](https://docs.github.com/en/github/site-policy/dmca-takedown-policy#a-how-does-this-actually-work).
- provided information on how to [submit a DMCA Counter Notice](https://docs.github.com/en/articles/guide-to-submitting-a-dmca-counter-notice).

To learn about when and why GitHub may process some notices this way, please visit our [README](https://github.com/github/dmca/blob/master/README.md#anatomy-of-a-takedown-notice).

---

**Are you the copyright holder or authorized to act on the copyright owner's behalf? If you are submitting this notice on behalf of a company, please be sure to use an email address on the company's domain. If you use a personal email address for a notice submitted on behalf of a company, we may not be able to process it.**

Yes, I am authorized to act on the copyright owner's behalf.

**Are you submitting a revised DMCA notice after GitHub Trust & Safety requested you make changes to your original notice?**

No

**Does your claim involve content on GitHub or npm.js?**

GitHub

**Please describe the nature of your copyright ownership or authorization to act on the owner's behalf.**

I am [private] of Randy labs, Lda. ([private]), a digital rights enforcement company engaged by The Football Association Premier League Limited (“Premier League”) to act on its behalf against unauthorised online distribution of Premier League audiovisual content. The Premier League’s letter of authorisation is available at: [private]

**Please provide a detailed description of the original copyrighted work that has allegedly been infringed.**

Premier League TV, the Premier League’s official linear channel, including live match footage, highlights and studio programming owned by the Premier League. In the US it is distributed under licence by Peacock (NBCUniversal) as an encrypted DASH stream. Our monitoring captured this stream being redistributed without authorisation between 11 and 14 October 2026.

**If the original work referenced above is available online, please provide a URL.**

https://www.premierleague.com

**We ask that a DMCA takedown notice list every specific file in the repository that is infringing, unless the entire contents of the repository are infringing on your copyright. Please clearly state that the entire repository is infringing, OR provide the specific files within the repository you would like removed.**

**Based on the above, I confirm that:**

Specific files within the repository are infringing

**Identify only the specific file URLs within the repository that is infringing:**

The following files contain playlist entries that point to the encrypted Premier League TV stream on Peacock’s CDN, together with the content decryption key needed to play it outside the authorised Peacock service. We request removal of those entries, or of the files if they cannot be separated:
https://github.com/iprtl/m3u/blob/live/Freetv.m3u  
https://github.com/geekyhimanshu/Khu/blob/main/WorldSports.m3u  
https://github.com/karepech/BakulwifiTV/blob/main/live-raw-grouped.m3u  
https://github.com/ottlat/ottlat.github.io/blob/main/mpd4.m3u  
https://github.com/sesukyothole/bainchiclotv/blob/main/phglobe.m3u

**Do you claim to have any technological measures in place to control access to your copyrighted content? Please see our <a href="https://docs.github.com/articles/guide-to-submitting-a-dmca-takedown-notice#complaints-about-anti-circumvention-technology">Complaints about Anti-Circumvention Technology</a> if you are unsure.**

Yes

**What technological measures do you have in place and how do they effectively control access to your copyrighted material?**

The stream is protected with Common Encryption (CENC, ClearKey scheme). Playback is meant to happen only inside the authorised Peacock service, which gives the content key to subscribed, entitled users. The listed files publish that content key in plain text next to the stream manifest URL, so any player can decrypt and show the content without going through Peacock’s access control. This bypasses an access-control measure under 17 U.S.C. § 1201 and also enables infringement of the Premier League’s exclusive rights of reproduction and public performance.

**How is the accused project designed to circumvent your technological protection measures?**

Each file is an M3U playlist built to be loaded into third-party IPTV players. For the Premier League TV entry, the playlist pairs the stream’s manifest URL on Peacock’s CDN with the content decryption key, written in plain text as a KID:KEY pair in the format those players read for ClearKey playback. The key was taken out of an authorised session and published so that anyone can decrypt the stream without a Peacock account, without authenticating, and without going through Peacock’s licence delivery. The entry has no purpose except to bypass that access control and give unauthorised viewers the decrypted content. The players fetch the encrypted segments directly from Peacock’s CDN and decrypt them locally with the published key.

**If you are reporting an allegedly infringing fork, please note that each fork is a distinct repository and <i>must be identified separately</i>. Please read more about <a href="https://docs.github.com/articles/dmca-takedown-policy#b-what-about-forks-or-whats-a-fork">forks.</a> As forks may often contain different material than in the parent repository, if you believe any of the repositories or files in the forks are infringing, please list each fork URL below:**

**Is the work licensed under an open source license?**

No

**What would be the best solution for the alleged infringement?**

Reported content must be removed

**Do you have the alleged infringer’s contact information? If so, please provide it.**

**I have a good faith belief that use of the copyrighted materials described above on the infringing web pages is not authorized by the copyright owner, or its agent, or the law.**

**I have taken <a href="https://www.lumendatabase.org/topics/22">fair use</a> into consideration.**

**I swear, under penalty of perjury, that the information in this notification is accurate and that I am the copyright owner, or am authorized to act on behalf of the owner, of an exclusive right that is allegedly infringed.**

**I have read and understand GitHub's <a href="https://docs.github.com/articles/guide-to-submitting-a-dmca-takedown-notice/">Guide to Submitting a DMCA Takedown Notice</a>.**

**So that we can get back to you, please provide either your telephone number or physical address.**

[private]

**Please type your full name for your signature.**

[private]

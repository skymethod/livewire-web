---
title: "Top Podcast CDNs by Episode Share (November 2026)"
description: "Ranked list of podcast CDNs (content delivery networks), based on number of new episodes published"
slug: "podcast-cdns-by-episode-share"
images:
- cdns-2026-11.png
date: 2026-12-01T18:33:00-05:00
lastmod: 2026-12-01T18:33:00-05:00
draft: false
rssrevision: 2026-11
---

In our third and final installment observing the current state of the podcast world, as measured by number of new episodes produced in November 2026, 
we wanted to take a look at which underlying CDNs serve which episodes, and which podcast hosting companies use which network.

*See our earlier analyses of [podcast hosts by episode share](/podcast-hosts-by-episode-share) and [podcast trackers by episode share](/podcast-trackers-by-episode-share)*

In general, every podcast episode has a single url that tells the podcast client app what to play.  However, this episode-level
url might redirect several times in the course a single download request, through various first and third-party trackers, before
ultimately landing at the internet host responsible for serving the audio file byte payload.  

This last entity in the chain is what we are interested in for this analysis.  Bandwidth costs are still non-trivial for hosting
providers, hence most of them use a third-party content delivery network (CDN) to minimize this cost, and also to provide lower-latency
global distribution.

{{% subscribe %}}
---

We started with our universe of _every single new podcast episode published_ (about 2.0 million in November 2026), and mapped the
underlying host of the last entity in the request chain to a known CDN or network provider.  We were able to identify the underlying
network for 99.99% of the universe.

61.36% of November's new podcast episodes were available over [IPv6](https://en.wikipedia.org/wiki/IPv6) (in addition to [IPv4](https://en.wikipedia.org/wiki/IPv4)), making them accessible to listeners in newer markets using IPv6-only mobile networks.

---

First, a quick chart of the top podcast CDNs over time, based on share of new episodes every month.

---

{{< graph cdnshares "Top Podcast CDNs by New Episode Share" "height:700px">}}
Month	Amazon Cloudfront	Akamai	Cloudflare	OVH	Hetzner	Triton Digital	Fastly	Hivelocity	CDN77	Amazon EC2	SoundStack	China Mobile	Amazon S3	Google Cloud	Zenlayer	Cogent	Hurricane Electric	Highwinds
Sep 2021	43.66	3.65	12.97	3.81	2.04	2.61	1.72		2.93									8.99
Oct 2021	43.45	3.70	12.99	3.87	1.96	2.38	1.72		2.69									8.90
Nov 2021	42.95	3.55	13.32	3.87	1.95	2.26	1.63		2.70									9.29
Dec 2021	44.96	4.10	13.63	4.13	1.83	2.20	1.09	1.55	2.69									9.22
Jan 2022	44.71	3.56	13.59	4.05	1.86	1.85	1.72	1.58	2.51									9.07
Feb 2022	45.91	3.97	13.72	4.06	1.86	1.62		1.87	2.70									8.09
Mar 2022	51.18	3.45	13.48	4.09	1.87	1.70	1.68	1.87	2.75									4.09
Apr 2022	51.94	3.67	12.71	4.27	1.78	1.86	1.66	1.72	2.47									3.95
May 2022	50.53	3.87	12.69	4.47	1.80	1.88	1.72	1.85	2.61									4.09
Jun 2022	50.08	4.03	12.14	4.72	1.82	2.07	1.71	2.01	2.70									4.32
Jul 2022	50.57	3.63	12.68	4.61	1.81	2.08	1.69	1.96	2.68									4.40
Aug 2022	51.07	3.41	13.82	4.32	1.69	2.08	1.56	1.93	2.10									4.70
Sep 2022	50.25	2.78	13.98	4.61	1.79	2.06	1.66	1.91	2.67									4.75
Oct 2022	49.87	2.60	14.70	4.60	1.78	2.07	1.68	1.85	2.50									4.93
Nov 2022	49.41	2.58	14.87	4.53	1.91	1.98	1.70	1.90	2.45									5.24
Dec 2022	49.64	2.65	14.64	4.57	2.03	1.99	1.60	1.95	2.36									5.24
Jan 2023	49.04	2.51	15.76	4.53	1.88	2.06	1.64	1.93	2.38									5.37
Feb 2023	49.39	2.28	15.95	4.64	1.97	1.94	1.59	1.92	2.23									5.34
Mar 2023	51.08	2.63	15.62	4.47	1.91	1.80	0.95	2.10	1.39									5.63
Apr 2023	51.56	2.03	15.23	4.59	1.84	1.67	1.41	1.98	2.07									5.73
May 2023	51.00	2.53	15.89	4.40	1.86	1.67	0.84	1.96	2.12									5.93
Jun 2023	48.84	2.37	15.47	4.75	1.94	2.02	1.69	2.30	2.03									6.18
Jul 2023	48.49	2.65	15.36	4.72	2.03	2.29	1.71	2.63									0.89	6.36
Aug 2023	48.84	2.54	15.23	4.70	2.11	2.32	1.53	2.66								1.09		6.93
Sep 2023	52.41	2.31	14.04	4.35	1.94	2.16	1.62	2.54								1.02		6.27
Oct 2023	54.38	2.12	14.07	3.99	1.86	1.85	1.60	2.35								0.97		5.83
Nov 2023	54.68	7.04	14.35	4.33	1.94	1.64	1.73	2.15								0.83	0.84	
Dec 2023	54.85	7.84	14.18	4.39	2.08	1.71	1.70	1.95								0.84	0.70	
Jan 2024	55.40	7.78	14.60	4.34	1.93	2.58	1.65	1.47			0.71					0.82		
Feb 2024	55.65	7.52	14.83	4.25	1.95	2.57	1.65	1.49			0.72					0.75		
Mar 2024	55.66	7.14	14.81	4.35	1.93	2.35	1.63	1.79			0.71					0.89		
Apr 2024	56.42	7.15	15.14	4.40	1.89	2.17	1.57	1.71					0.67			0.79		
May 2024	57.11	7.12	13.80	4.36	1.89	2.39	1.60	1.66			0.73					0.78		
Jun 2024	55.86	7.27	13.91	4.59	1.95	2.68	1.64	1.69			0.75					0.82		
Jul 2024	56.11	7.48	14.20	4.57	1.99	2.53	1.56	1.70			0.76		0.70					
Aug 2024	55.93	8.02	14.14	4.52	1.95	2.44	1.45	1.46			0.81		0.66					
Sep 2024	56.64	7.02	14.57	4.53	1.96	2.46	1.60	1.18			0.73		0.67					
Oct 2024	56.74	7.37	13.59	4.65	1.98	3.01	1.58	0.95			0.79		0.59					
Nov 2024	57.07	7.19	13.77	4.84	2.07	2.62	1.61	1.26			0.75				0.60			
Dec 2024	57.67	7.03	14.05	4.65	2.08	2.15	1.56	1.21			0.62				0.60			
Jan 2025	60.90	6.36	15.57	4.33	1.91	1.47	1.38	0.60					0.56	0.44				
Feb 2025	61.91	6.09	15.23	4.27	1.95	1.37	1.27	0.47					0.57	0.41				
Mar 2025	62.32	5.73	15.49	4.44	1.93	1.35	1.31	0.47					0.58	0.41				
Apr 2025	60.78	6.14	15.78	4.61	1.96	1.30	1.40		0.74		0.45		0.56					
May 2025	60.70	6.39	14.50	4.62	2.06	1.46	1.43		0.92		0.52		0.56					
Jun 2025	60.79	6.45	15.03	4.55	2.04	1.22	1.45		0.84		0.47		0.58					
Jul 2025	61.40	6.39	15.24	4.48	2.12	1.20	1.36		0.74		0.47		0.51					
Aug 2025	61.05	6.69	15.07	4.46	1.95	1.27	1.29		0.69		0.58		0.53					
Sep 2025	63.27	6.05	16.10	4.06	1.88	0.85	1.24		0.65		0.36		0.50					
Oct 2025	65.39	5.52	15.64	3.77	2.04	0.64	1.12	0.37	0.62				0.44					
Nov 2025	61.55	6.25	14.62	4.45	2.10	1.39	1.32	0.65	0.87		0.60							
Dec 2025	57.27	7.32	13.51	5.36	2.10	2.31	1.52	0.95	1.03		0.82							
Jan 2026	58.26	7.18	13.54	5.04	2.02	2.19	1.44	0.96	0.96		0.78							
Feb 2026	59.82	6.95	13.39	5.06	2.02	1.79	1.40	0.83	0.84		0.77							
Mar 2026	59.17	6.91	13.98	4.79	2.05	1.61	1.35	0.77	0.75		0.81							
Apr 2026	59.10	6.88	14.33	4.73	1.96	1.60	1.30	0.75	0.74		0.80							
May 2026	59.19	6.89	13.82	5.12	2.04	1.82	1.29	0.83	0.81		0.82							
Jun 2026	56.96	7.27	14.67	5.14	2.21	1.95	1.36	0.93	0.84		0.91							
Jul 2026	59.82	6.99	13.67	4.93	1.98	1.85	1.20	0.94	0.70		0.97							
Aug 2026	70.79	5.10	9.94	3.48	1.43	1.24	0.89	0.68			0.75	0.52						
Sep 2026	61.79	6.57	13.14	4.46	1.95	1.65	1.20	0.86	0.68		0.85							
Oct 2026	64.66	7.69	6.99	4.91	1.99	1.91	1.39	1.07	0.82		0.99							
Nov 2026	64.64	8.27	7.57	3.97	2.01	1.85	1.42	0.97	0.81	0.70								
{{< /graph >}}

---

{{< a "https://aws.amazon.com/cloudfront/" "Amazon Cloudfront" >}} and {{< a "https://www.cloudflare.com/cdn/" "Cloudflare" >}} have historically been the top two CDNs of new podcast episodes.

Now let's graph the same data again, excluding them to see the others more clearly.

---

{{< graph trackershares2 "Top Podcast CDNs by New Episode Share (excluding top 2)" "height:500px,colorShift:2">}}
Month	Akamai	OVH	Hetzner	Triton Digital	Fastly	Hivelocity	CDN77	Amazon EC2	SoundStack	China Mobile	Amazon S3	Google Cloud	Zenlayer	Cogent	Hurricane Electric	Highwinds
Sep 2021	3.65	3.81	2.04	2.61	1.72		2.93									8.99
Oct 2021	3.70	3.87	1.96	2.38	1.72		2.69									8.90
Nov 2021	3.55	3.87	1.95	2.26	1.63		2.70									9.29
Dec 2021	4.10	4.13	1.83	2.20	1.09	1.55	2.69									9.22
Jan 2022	3.56	4.05	1.86	1.85	1.72	1.58	2.51									9.07
Feb 2022	3.97	4.06	1.86	1.62		1.87	2.70									8.09
Mar 2022	3.45	4.09	1.87	1.70	1.68	1.87	2.75									4.09
Apr 2022	3.67	4.27	1.78	1.86	1.66	1.72	2.47									3.95
May 2022	3.87	4.47	1.80	1.88	1.72	1.85	2.61									4.09
Jun 2022	4.03	4.72	1.82	2.07	1.71	2.01	2.70									4.32
Jul 2022	3.63	4.61	1.81	2.08	1.69	1.96	2.68									4.40
Aug 2022	3.41	4.32	1.69	2.08	1.56	1.93	2.10									4.70
Sep 2022	2.78	4.61	1.79	2.06	1.66	1.91	2.67									4.75
Oct 2022	2.60	4.60	1.78	2.07	1.68	1.85	2.50									4.93
Nov 2022	2.58	4.53	1.91	1.98	1.70	1.90	2.45									5.24
Dec 2022	2.65	4.57	2.03	1.99	1.60	1.95	2.36									5.24
Jan 2023	2.51	4.53	1.88	2.06	1.64	1.93	2.38									5.37
Feb 2023	2.28	4.64	1.97	1.94	1.59	1.92	2.23									5.34
Mar 2023	2.63	4.47	1.91	1.80	0.95	2.10	1.39									5.63
Apr 2023	2.03	4.59	1.84	1.67	1.41	1.98	2.07									5.73
May 2023	2.53	4.40	1.86	1.67	0.84	1.96	2.12									5.93
Jun 2023	2.37	4.75	1.94	2.02	1.69	2.30	2.03									6.18
Jul 2023	2.65	4.72	2.03	2.29	1.71	2.63									0.89	6.36
Aug 2023	2.54	4.70	2.11	2.32	1.53	2.66								1.09		6.93
Sep 2023	2.31	4.35	1.94	2.16	1.62	2.54								1.02		6.27
Oct 2023	2.12	3.99	1.86	1.85	1.60	2.35								0.97		5.83
Nov 2023	7.04	4.33	1.94	1.64	1.73	2.15								0.83	0.84	
Dec 2023	7.84	4.39	2.08	1.71	1.70	1.95								0.84	0.70	
Jan 2024	7.78	4.34	1.93	2.58	1.65	1.47			0.71					0.82		
Feb 2024	7.52	4.25	1.95	2.57	1.65	1.49			0.72					0.75		
Mar 2024	7.14	4.35	1.93	2.35	1.63	1.79			0.71					0.89		
Apr 2024	7.15	4.40	1.89	2.17	1.57	1.71					0.67			0.79		
May 2024	7.12	4.36	1.89	2.39	1.60	1.66			0.73					0.78		
Jun 2024	7.27	4.59	1.95	2.68	1.64	1.69			0.75					0.82		
Jul 2024	7.48	4.57	1.99	2.53	1.56	1.70			0.76		0.70					
Aug 2024	8.02	4.52	1.95	2.44	1.45	1.46			0.81		0.66					
Sep 2024	7.02	4.53	1.96	2.46	1.60	1.18			0.73		0.67					
Oct 2024	7.37	4.65	1.98	3.01	1.58	0.95			0.79		0.59					
Nov 2024	7.19	4.84	2.07	2.62	1.61	1.26			0.75				0.60			
Dec 2024	7.03	4.65	2.08	2.15	1.56	1.21			0.62				0.60			
Jan 2025	6.36	4.33	1.91	1.47	1.38	0.60					0.56	0.44				
Feb 2025	6.09	4.27	1.95	1.37	1.27	0.47					0.57	0.41				
Mar 2025	5.73	4.44	1.93	1.35	1.31	0.47					0.58	0.41				
Apr 2025	6.14	4.61	1.96	1.30	1.40		0.74		0.45		0.56					
May 2025	6.39	4.62	2.06	1.46	1.43		0.92		0.52		0.56					
Jun 2025	6.45	4.55	2.04	1.22	1.45		0.84		0.47		0.58					
Jul 2025	6.39	4.48	2.12	1.20	1.36		0.74		0.47		0.51					
Aug 2025	6.69	4.46	1.95	1.27	1.29		0.69		0.58		0.53					
Sep 2025	6.05	4.06	1.88	0.85	1.24		0.65		0.36		0.50					
Oct 2025	5.52	3.77	2.04	0.64	1.12	0.37	0.62				0.44					
Nov 2025	6.25	4.45	2.10	1.39	1.32	0.65	0.87		0.60							
Dec 2025	7.32	5.36	2.10	2.31	1.52	0.95	1.03		0.82							
Jan 2026	7.18	5.04	2.02	2.19	1.44	0.96	0.96		0.78							
Feb 2026	6.95	5.06	2.02	1.79	1.40	0.83	0.84		0.77							
Mar 2026	6.91	4.79	2.05	1.61	1.35	0.77	0.75		0.81							
Apr 2026	6.88	4.73	1.96	1.60	1.30	0.75	0.74		0.80							
May 2026	6.89	5.12	2.04	1.82	1.29	0.83	0.81		0.82							
Jun 2026	7.27	5.14	2.21	1.95	1.36	0.93	0.84		0.91							
Jul 2026	6.99	4.93	1.98	1.85	1.20	0.94	0.70		0.97							
Aug 2026	5.10	3.48	1.43	1.24	0.89	0.68			0.75	0.52						
Sep 2026	6.57	4.46	1.95	1.65	1.20	0.86	0.68		0.85							
Oct 2026	7.69	4.91	1.99	1.91	1.39	1.07	0.82		0.99							
Nov 2026	8.27	3.97	2.01	1.85	1.42	0.97	0.81	0.70								
{{< /graph >}}

---

And finally, the top 50 podcast content delivery networks ordered by share percentage of new episodes published during 
the month of November 2026.

If significant, we also list the top podcast hosting companies using each CDN, and the percentage of their own episodes allocated to the network.

---

### 1. [Amazon Cloudfront · 64.64%](https://aws.amazon.com/cloudfront/)

Amazon CloudFront is a content delivery network (CDN) operated by Amazon Web Services with over 275 edge locations on six continents.

For episodes that used Amazon Cloudfront, 75.52% were available over [IPv6](https://en.wikipedia.org/wiki/IPv6), and here are the top underlying podcast hosts, and percentage of their own episodes allocated to this network:

1. {{< a "https://creators.spotify.com/" "Spotify for Creators" >}} {{< span "weak" "100%" >}}
2. {{< a "https://www.spreaker.com/" "Spreaker" >}} {{< span "weak" "100%" >}}
3. {{< a "https://www.buzzsprout.com/" "Buzzsprout" >}} {{< span "weak" "100%" >}}
4. {{< a "https://simplecast.com/" "Simplecast" >}} {{< span "weak" "100%" >}}
5. {{< a "https://rss.com/" "RSS.com" >}} {{< span "weak" "100%" >}}
6. {{< a "https://www.acast.com/" "Acast" >}} {{< span "weak" "99%" >}}
7. {{< a "https://omnystudio.com/learn" "Omny Studio" >}} {{< span "weak" "46%" >}}
8. {{< a "https://libsyn.com/" "Libsyn" >}} {{< span "weak" "77%" >}}
9. {{< a "https://soundcloud.com/stream" "Soundcloud" >}} {{< span "weak" "100%" >}}
10. {{< a "https://firstory.me/" "Firstory" >}} {{< span "weak" "100%" >}}
---

### 2. [Akamai · 8.27%](https://www.akamai.com/)

Akamai is a global content delivery network (CDN), cybersecurity, and cloud service company, providing web and Internet security services. Akamai's Intelligent Edge Platform is one of the world's largest distributed computing platforms.

For episodes that used Akamai, 27.38% were available over [IPv6](https://en.wikipedia.org/wiki/IPv6), and here are the top underlying podcast hosts, and percentage of their own episodes allocated to this network:

1. {{< a "https://www.megaphone.fm/" "Megaphone" >}} {{< span "weak" "100%" >}}
2. {{< a "https://www.captivate.fm/" "Captivate" >}} {{< span "weak" "98%" >}}
3. {{< a "https://www.deutschlandradio.de/" "Deutschlandradio" >}} {{< span "weak" "100%" >}}
4. {{< a "https://www.npr.org/" "NPR" >}} {{< span "weak" "100%" >}}
5. {{< a "https://sverigesradio.se/" "Sveriges Radio" >}} {{< span "weak" "100%" >}}
6. {{< a "https://www.srf.ch/" "SRF" >}} {{< span "weak" "100%" >}}
7. {{< a "https://www.ndr.de/" "Norddeutscher Rundfunk" >}} {{< span "weak" "100%" >}}
8. {{< a "https://www3.nhk.or.jp/news/" "NHK" >}} {{< span "weak" "100%" >}}
9. {{< a "https://www.wdr.de/" "Westdeutscher Rundfunk" >}} {{< span "weak" "100%" >}}
10. {{< a "http://www.npo.nl/" "Nederlandse Publieke Omroep" >}} {{< span "weak" "51%" >}}
---

### 3. [Cloudflare · 7.57%](https://www.cloudflare.com/cdn/)

Cloudflare is an American web infrastructure and website security company that provides content delivery network (in over 250 cites in over 100 countries) and DDoS mitigation services. Cloudflare's services sit between a website's visitor and the customer's hosting provider, acting as a reverse proxy for websites.

For episodes that used Cloudflare, 98.29% were available over [IPv6](https://en.wikipedia.org/wiki/IPv6), and here are the top underlying podcast hosts, and percentage of their own episodes allocated to this network:

1. {{< a "https://transistor.fm/" "Transistor" >}} {{< span "weak" "100%" >}}
2. {{< a "https://www.soundon.fm/" "SoundOn" >}} {{< span "weak" "92%" >}}
3. {{< a "https://www.ausha.co/" "Ausha" >}} {{< span "weak" "87%" >}}
4. {{< a "https://stand.fm/" "stand.fm" >}} {{< span "weak" "100%" >}}
5. {{< a "https://castos.com/" "Castos" >}} {{< span "weak" "73%" >}}
6. {{< a "https://www.podomatic.com/" "Podomatic" >}} {{< span "weak" "93%" >}}
7. {{< a "https://kajabi.com/" "Kajabi" >}} {{< span "weak" "100%" >}}
8. {{< a "https://www.sermonaudio.com/" "SermonAudio" >}} {{< span "weak" "98%" >}}
9. {{< a "https://www.podserve.fm/" "PodServe.fm" >}} {{< span "weak" "100%" >}}
10. {{< a "https://www.pinecast.com/" "Pinecast" >}} {{< span "weak" "100%" >}}
---

### 4. [OVH · 3.97%](https://www.ovh.com/world/)

OVH is a French cloud computing company which offers VPS, dedicated servers and other web services. As of 2016 OVH owned the world's largest data center in surface area.

For episodes that used OVH, 5.47% were available over [IPv6](https://en.wikipedia.org/wiki/IPv6), and here are the top underlying podcast hosts, and percentage of their own episodes allocated to this network:

1. {{< a "https://www.podbean.com/" "Podbean" >}} {{< span "weak" "85%" >}}
2. {{< a "https://octopus.saooti.com/" "Octopus" >}} {{< span "weak" "93%" >}}
3. {{< a "https://enacast.com/" "Enacast" >}} {{< span "weak" "100%" >}}
4. {{< a "https://flightcast.com/" "Flightcast" >}} {{< span "weak" "96%" >}}
5. {{< a "https://www.ausha.co/" "Ausha" >}} {{< span "weak" "10%" >}}
6. {{< a "https://www.chga.fm/" "CHGA" >}} {{< span "weak" "100%" >}}
---

### 5. [Hetzner · 2.01%](https://www.hetzner.com/)

Hetzner Online GmbH is an Internet hosting company and data center operator based in Gunzenhausen, Germany.

For episodes that used Hetzner, 14.42% were available over [IPv6](https://en.wikipedia.org/wiki/IPv6), and here are the top underlying podcast hosts, and percentage of their own episodes allocated to this network:

1. {{< a "https://www.podigee.com/" "Podigee" >}} {{< span "weak" "100%" >}}
2. {{< a "https://www.podcaster.de/" "podcaster.de" >}} {{< span "weak" "100%" >}}
3. {{< a "https://iono.fm/" "iono.fm" >}} {{< span "weak" "100%" >}}
4. {{< a "https://letscast.fm/" "LetsCast.fm" >}} {{< span "weak" "100%" >}}
5. {{< a "https://kabbalahmedia.info/" "Kabbalah Media" >}} {{< span "weak" "100%" >}}
6. {{< a "https://hearthis.at/" "hearthis.at" >}} {{< span "weak" "100%" >}}
7. {{< a "https://prestocast.com/" "PrestoCast" >}} {{< span "weak" "100%" >}}
8. {{< a "https://kostenlos-hosten.de/" "Podcastbude" >}} {{< span "weak" "100%" >}}
9. {{< a "https://www.audiorella.com/" "Audiorella" >}} {{< span "weak" "85%" >}}
10. {{< a "https://kerkdienstgemist.nl/" "Kerkdienst Gemist" >}} {{< span "weak" "100%" >}}
---

### 6. [Triton Digital · 1.85%](https://www.tritondigital.com/)

Triton Digital, formerly Triton Media Group, is a digital audio technology and advertising company based in Los Angeles.

For episodes that used Triton Digital, none were available over [IPv6](https://en.wikipedia.org/wiki/IPv6).

---

### 7. [Fastly · 1.42%](https://www.fastly.com/products/cdn)

Fastly's CDN service follows the reverse proxy model, routing all website traffic through their own servers instead of providing a 'cdn.mydomain.com' address to store site-specific files. It then fetches content from the point of presence nearest to the location of the requesting user, out of nearly 60 worldwide.

For episodes that used Fastly, 9.27% were available over [IPv6](https://en.wikipedia.org/wiki/IPv6), and here are the top underlying podcast hosts, and percentage of their own episodes allocated to this network:

1. {{< a "http://www.art19.com/" "ART19" >}} {{< span "weak" "100%" >}}
2. {{< a "https://www.squarespace.com/" "Squarespace" >}} {{< span "weak" "100%" >}}
3. {{< a "https://pod.space/" "Podspace" >}} {{< span "weak" "100%" >}}
4. {{< a "https://github.com/" "GitHub" >}} {{< span "weak" "100%" >}}
5. {{< a "https://www.podcast.co/" "Podcast.co" >}} {{< span "weak" "100%" >}}
6. {{< a "https://sermons.faithlife.com/" "Faithlife Sermons" >}} {{< span "weak" "100%" >}}
7. {{< a "https://www.ondacero.es/" "Onda Cero" >}} {{< span "weak" "41%" >}}
8. {{< a "http://www.npo.nl/" "Nederlandse Publieke Omroep" >}} {{< span "weak" "34%" >}}
---

### 8. [Hivelocity · 0.97%](https://www.hivelocity.net/)

Hivelocity provides Dedicated Servers, Colocation and Cloud Hosting services to customers from over 130 countries since 2002. Hivelocity operates 31 data centers on 4 continents.

For episodes that used Hivelocity, none were available over [IPv6](https://en.wikipedia.org/wiki/IPv6), and here are the top underlying podcast hosts, and percentage of their own episodes allocated to this network:

1. {{< a "https://omnystudio.com/learn" "Omny Studio" >}} {{< span "weak" "16%" >}}
2. {{< a "https://www.tritondigital.com/" "Triton Digital" >}} {{< span "weak" "23%" >}}
---

### 9. [CDN77 · 0.81%](https://www.cdn77.com/)

CDN77 provides a solid set of content delivery products and solutions all over the world, with 33 PoPs on 5 continents.

For episodes that used CDN77, 80.89% were available over [IPv6](https://en.wikipedia.org/wiki/IPv6), and here are the top underlying podcast hosts, and percentage of their own episodes allocated to this network:

1. {{< a "https://www.ivoox.com/" "iVoox" >}} {{< span "weak" "44%" >}}
---

### 10. [Amazon EC2 · 0.70%](https://aws.amazon.com/ec2/)

Amazon Elastic Compute Cloud (Amazon EC2) is a cloud computing service on Amazon Web Services (AWS) that provides resizable virtual servers — called instances — for running applications in the cloud.

For episodes that used Amazon EC2, 1.90% were available over [IPv6](https://en.wikipedia.org/wiki/IPv6), and here are the top underlying podcast hosts, and percentage of their own episodes allocated to this network:

1. {{< a "https://www.podbean.com/" "Podbean" >}} {{< span "weak" "15%" >}}
2. {{< a "http://www.npo.nl/" "Nederlandse Publieke Omroep" >}} {{< span "weak" "15%" >}}
3. {{< a "https://afripods.africa/" "Afripods" >}} {{< span "weak" "100%" >}}
---

### 11-50.

11. {{< a "https://soundstack.com/" "SoundStack · 0.68%" >}}
12. {{< a "https://www.chinaunicom.com.cn/" "China Unicom · 0.68%" >}}
13. {{< a "https://teraswitch.com/" "Teraswitch · 0.53%" >}}
14. {{< a "https://aws.amazon.com/s3/" "Amazon S3 · 0.40%" >}}
15. {{< a "https://cloud.google.com/" "Google Cloud · 0.35%" >}}
16. {{< a "https://www.deft.com/" "Deft · 0.30%" >}}
17. {{< a "https://1gservers.com/" "1G Servers · 0.26%" >}}
18. {{< a "https://www.cra.cz/" "cra.cz · 0.22%" >}}
19. {{< a "https://www.kinescope.com/" "Kinescope · 0.21%" >}}
20. {{< a "https://moji.fr/" "moji · 0.19%" >}}

<br>

21. {{< a "https://www.sharp-stream.com/" "Sharpstream · 0.19%" >}}
22. {{< a "https://www.backblaze.com/" "Backblaze · 0.15%" >}}
23. {{< a "https://archive.org/" "Internet Archive · 0.14%" >}}
24. {{< a "https://he.net/" "Hurricane Electric · 0.12%" >}}
25. {{< a "https://www.cogentco.com/en/" "Cogent · 0.11%" >}}
26. {{< a "https://cloud.ionos.com/" "IONOS Cloud · 0.10%" >}}
27. {{< a "https://www.aruba.it/" "Aruba.it · 0.10%" >}}
28. {{< a "https://www.swan.sk/" "SWAN · 0.09%" >}}
29. {{< a "https://www.hostinger.com/" "Hostinger · 0.09%" >}}
30. {{< a "https://www.digitalocean.com/" "DigitalOcean · 0.09%" >}}

<br>

31. {{< a "https://www.linode.com/" "Linode · 0.08%" >}}
32. {{< a "https://microsoft.com/" "Microsoft · 0.08%" >}}
33. {{< a "https://edgeuno.com/" "Edgeuno · 0.07%" >}}
34. {{< a "https://www.dreamhost.com/" "DreamHost · 0.07%" >}}
35. {{< a "https://en.wikipedia.org/wiki/Endurance_International_Group" "Unified Layer · 0.07%" >}}
36. {{< a "https://bunny.net/" "Bunny · 0.07%" >}}
37. {{< a "https://netrack.ru/" "NETRACK Russia · 0.07%" >}}
38. {{< a "https://www.o2switch.fr/" "o2switch · 0.07%" >}}
39. {{< a "http://www.uplus.co.kr/home/Index.hpi" "LG DACOM · 0.06%" >}}
40. {{< a "https://cloud.oracle.com/" "Oracle Cloud · 0.06%" >}}

<br>

41. {{< a "https://skbroadband.com/" "SK Broadband · 0.06%" >}}
42. {{< a "https://webhost1.ru/" "Webhost LLC · 0.05%" >}}
43. {{< a "https://www.mediastream.co/" "Mediastream · 0.05%" >}}
44. {{< a "https://apa.at/about/apa-tech/" "APA Tech · 0.05%" >}}
45. {{< a "https://www.godaddy.com/" "GoDaddy · 0.05%" >}}
46. {{< a "https://www.hosteurope.de/en/" "Host Europe · 0.04%" >}}
47. {{< a "https://www.gmo.jp/en/" "GMO Internet Group · 0.04%" >}}
48. {{< a "https://www.leaseweb.com/" "Leaseweb · 0.04%" >}}
49. {{< a "https://aws.amazon.com/" "Other AWS · 0.04%" >}}
50. {{< a "https://all-inkl.com/" "Neue Medien Münnich · 0.04%" >}}

---
Analysis by [John Spurlock](https://twitter.com/johnspurlock)

Thanks to the [Podcast Index](https://podcastindex.org/) and other sources, for giving us signals of when 
to check for new episodes in public podcasts.

Also thanks to the [Open Podcast Analytics Working Group](https://github.com/opawg) for maintaining a list of media url patterns and analytics services patterns.
We've incorporated these patterns along with some of our own to come up with the host and analytics service identification and metadata for this ranking.

And thanks to folks working at various networks to help us identify each one as accurately as possible.

---

*Updated 2026-12-01, with data for the month of November 2026.*

*Updated 2026-11-01, with data for the month of October 2026.*

*Updated 2026-10-02, with data for the month of September 2026.*

*Updated 2026-09-01, with data for the month of August 2026.*

*Updated 2026-08-01, with data for the month of July 2026.*

*Updated 2026-07-02, with data for the month of June 2026.*

*Updated 2026-06-07, with data for the month of May 2026. Added IPv6 availability info.*

*Updated 2026-05-02, with data for the month of April 2026.*

*Updated 2026-04-04, with data for the month of March 2026.*

*Updated 2026-03-02, with data for the month of February 2026.*

*Updated 2026-02-02, with data for the month of January 2026.*

*Updated 2026-01-02, with data for the month of December 2025.*

*Updated 2025-12-05, with data for the month of November 2025.*

*Updated 2025-11-01, with data for the month of October 2025.*

*Updated 2025-10-02, with data for the month of September 2025.*

*Updated 2025-09-01, with data for the month of August 2025.*

*Updated 2025-08-04, with data for the month of July 2025.*

*Updated 2025-07-01, with data for the month of June 2025.*

*Updated 2025-06-01, with data for the month of May 2025.*

*Updated 2025-05-02, with data for the month of April 2025.*

*Updated 2025-04-05, with data for the month of March 2025.*

*Updated 2025-03-01, with data for the month of February 2025.*

*Updated 2025-02-03, with data for the month of January 2025.*

*Updated 2025-01-02, with data for the month of December 2024.*

*Updated 2024-12-01, with data for the month of November 2024.*

*Updated 2024-11-06, with data for the month of October 2024.*

*Updated 2024-10-01, with data for the month of September 2024.*

*Updated 2024-09-01, with data for the month of August 2024.*

*Updated 2024-08-01, with data for the month of July 2024.*

*Updated 2024-07-02, with data for the month of June 2024.*

*Updated 2024-06-01, with data for the month of May 2024.*

*Updated 2024-05-01, with data for the month of April 2024.*

*Updated 2024-04-02, with data for the month of March 2024.*

*Updated 2024-03-02, with data for the month of February 2024.*

*Updated 2024-02-02, with data for the month of January 2024.*

*Updated 2024-01-02, with data for the month of December 2023.*

*Updated 2023-12-03, with data for the month of November 2023. [Highwinds/StackPath exited the CDN business, contracts moved to Akamai](https://www.datacenterdynamics.com/en/news/stackpath-quits-cdn-business-akamai-buys-enterprise-customer-contracts/).*

*Updated 2023-11-02, with data for the month of October 2023.*

*Updated 2023-10-01, with data for the month of September 2023.*

*Updated 2023-09-01, with data for the month of August 2023.*

*Updated 2023-08-02, with data for the month of July 2023.*

*Updated 2023-07-01, with data for the month of June 2023.*

*Updated 2023-06-01, with data for the month of May 2023.*

*Updated 2023-05-05, with data for the month of April 2023.*

*Updated 2023-04-01, with data for the month of March 2023.*

*Updated 2023-03-01, with data for the month of February 2023.*

*Updated 2023-02-01, with data for the month of January 2023.*

*Updated 2023-01-02, with data for the month of December 2022.*

*Updated 2022-12-01, with data for the month of November 2022.*

*Updated 2022-11-03, with data for the month of October 2022.*

*Updated 2022-10-03, with data for the month of September 2022.*

*Updated 2022-09-01, with data for the month of August 2022.*

*Updated 2022-08-01, with data for the month of July 2022.*

*Updated 2022-07-01, with data for the month of June 2022.*

*Updated 2022-06-01, with data for the month of May 2022.*

*Updated 2022-05-01, with data for the month of April 2022.*

*Updated 2022-04-05, RSS Podcasting is now known as RSS.com.*

*Updated 2022-04-04, with data for the month of March 2022 and a new graph.*

*Updated 2022-03-03, with data for the month of February 2022.*

*Updated 2022-02-10, with data for the month of January 2022.*

*Updated 2022-01-10, with data for the month of December 2021.*

*Updated 2021-11-15, with data for the month of November 2021.*

*Updated 2021-11-15, with data for the month of October 2021.*

*Updated 2021-10-21: Was showing the top 20, now showing the top 50, added thanks about feedback from networks.*

---
Previous versions:
 - [Podcast Host Rankings by Episode Share (October 2026)](/archive/podcast-cdns-by-episode-share-october-2026/)
 - [Podcast Host Rankings by Episode Share (September 2026)](/archive/podcast-cdns-by-episode-share-september-2026/)
 - [Podcast Host Rankings by Episode Share (August 2026)](/archive/podcast-cdns-by-episode-share-august-2026/)
 - [Podcast Host Rankings by Episode Share (July 2026)](/archive/podcast-cdns-by-episode-share-july-2026/)
 - [Podcast Host Rankings by Episode Share (June 2026)](/archive/podcast-cdns-by-episode-share-june-2026/)
 - [Podcast Host Rankings by Episode Share (May 2026)](/archive/podcast-cdns-by-episode-share-may-2026/)
 - [Podcast Host Rankings by Episode Share (April 2026)](/archive/podcast-cdns-by-episode-share-april-2026/)
 - [Podcast Host Rankings by Episode Share (March 2026)](/archive/podcast-cdns-by-episode-share-march-2026/)
 - [Podcast Host Rankings by Episode Share (February 2026)](/archive/podcast-cdns-by-episode-share-february-2026/)
 - [Podcast Host Rankings by Episode Share (January 2026)](/archive/podcast-cdns-by-episode-share-january-2026/)
 - [Podcast Host Rankings by Episode Share (December 2025)](/archive/podcast-cdns-by-episode-share-december-2025/)
 - [Podcast Host Rankings by Episode Share (November 2025)](/archive/podcast-cdns-by-episode-share-november-2025/)
 - [Podcast Host Rankings by Episode Share (October 2025)](/archive/podcast-cdns-by-episode-share-october-2025/)
 - [Podcast Host Rankings by Episode Share (September 2025)](/archive/podcast-cdns-by-episode-share-september-2025/)
 - [Podcast Host Rankings by Episode Share (August 2025)](/archive/podcast-cdns-by-episode-share-august-2025/)
 - [Podcast Host Rankings by Episode Share (July 2025)](/archive/podcast-cdns-by-episode-share-july-2025/)
 - [Podcast Host Rankings by Episode Share (June 2025)](/archive/podcast-cdns-by-episode-share-june-2025/)
 - [Podcast Host Rankings by Episode Share (May 2025)](/archive/podcast-cdns-by-episode-share-may-2025/)
 - [Podcast Host Rankings by Episode Share (April 2025)](/archive/podcast-cdns-by-episode-share-april-2025/)
 - [Podcast Host Rankings by Episode Share (March 2025)](/archive/podcast-cdns-by-episode-share-march-2025/)
 - [Podcast Host Rankings by Episode Share (February 2025)](/archive/podcast-cdns-by-episode-share-february-2025/)
 - [Podcast Host Rankings by Episode Share (January 2025)](/archive/podcast-cdns-by-episode-share-january-2025/)
 - [Podcast Host Rankings by Episode Share (December 2024)](/archive/podcast-cdns-by-episode-share-december-2024/)
 - [Podcast Host Rankings by Episode Share (November 2024)](/archive/podcast-cdns-by-episode-share-november-2024/)
 - [Podcast Host Rankings by Episode Share (October 2024)](/archive/podcast-cdns-by-episode-share-october-2024/)
 - [Podcast Host Rankings by Episode Share (September 2024)](/archive/podcast-cdns-by-episode-share-september-2024/)
 - [Podcast Host Rankings by Episode Share (August 2024)](/archive/podcast-cdns-by-episode-share-august-2024/)
 - [Podcast Host Rankings by Episode Share (July 2024)](/archive/podcast-cdns-by-episode-share-july-2024/)
 - [Podcast Host Rankings by Episode Share (June 2024)](/archive/podcast-cdns-by-episode-share-june-2024/)
 - [Podcast Host Rankings by Episode Share (May 2024)](/archive/podcast-cdns-by-episode-share-may-2024/)
 - [Podcast Host Rankings by Episode Share (April 2024)](/archive/podcast-cdns-by-episode-share-april-2024/)
 - [Podcast Host Rankings by Episode Share (March 2024)](/archive/podcast-cdns-by-episode-share-march-2024/)
 - [Podcast Host Rankings by Episode Share (February 2024)](/archive/podcast-cdns-by-episode-share-february-2024/)
 - [Podcast Host Rankings by Episode Share (January 2024)](/archive/podcast-cdns-by-episode-share-january-2024/)
 - [Podcast Host Rankings by Episode Share (December 2023)](/archive/podcast-cdns-by-episode-share-december-2023/)
 - [Podcast Host Rankings by Episode Share (November 2023)](/archive/podcast-cdns-by-episode-share-november-2023/)
 - [Podcast Host Rankings by Episode Share (October 2023)](/archive/podcast-cdns-by-episode-share-october-2023/)
 - [Podcast Host Rankings by Episode Share (September 2023)](/archive/podcast-cdns-by-episode-share-september-2023/)
 - [Podcast Host Rankings by Episode Share (August 2023)](/archive/podcast-cdns-by-episode-share-august-2023/)
 - [Podcast Host Rankings by Episode Share (July 2023)](/archive/podcast-cdns-by-episode-share-july-2023/)
 - [Podcast Host Rankings by Episode Share (June 2023)](/archive/podcast-cdns-by-episode-share-june-2023/)
 - [Podcast Host Rankings by Episode Share (May 2023)](/archive/podcast-cdns-by-episode-share-may-2023/)
 - [Podcast Host Rankings by Episode Share (April 2023)](/archive/podcast-cdns-by-episode-share-april-2023/)
 - [Podcast Host Rankings by Episode Share (March 2023)](/archive/podcast-cdns-by-episode-share-march-2023/)
 - [Podcast Host Rankings by Episode Share (February 2023)](/archive/podcast-cdns-by-episode-share-february-2023/)
 - [Podcast Host Rankings by Episode Share (January 2023)](/archive/podcast-cdns-by-episode-share-january-2023/)
 - [Podcast Host Rankings by Episode Share (December 2022)](/archive/podcast-cdns-by-episode-share-december-2022/)
 - [Podcast Host Rankings by Episode Share (November 2022)](/archive/podcast-cdns-by-episode-share-november-2022/)
 - [Podcast Host Rankings by Episode Share (October 2022)](/archive/podcast-cdns-by-episode-share-october-2022/)
 - [Podcast Host Rankings by Episode Share (September 2022)](/archive/podcast-cdns-by-episode-share-september-2022/)
 - [Podcast Host Rankings by Episode Share (August 2022)](/archive/podcast-cdns-by-episode-share-august-2022/)
 - [Podcast Host Rankings by Episode Share (July 2022)](/archive/podcast-cdns-by-episode-share-july-2022/)
 - [Podcast Host Rankings by Episode Share (June 2022)](/archive/podcast-cdns-by-episode-share-june-2022/)
 - [Podcast Host Rankings by Episode Share (May 2022)](/archive/podcast-cdns-by-episode-share-may-2022/)
 - [Podcast Host Rankings by Episode Share (April 2022)](/archive/podcast-cdns-by-episode-share-april-2022/)
 - [Podcast Host Rankings by Episode Share (March 2022)](/archive/podcast-cdns-by-episode-share-march-2022/)
 - [Podcast Host Rankings by Episode Share (February 2022)](/archive/podcast-cdns-by-episode-share-february-2022/)
 - [Podcast Host Rankings by Episode Share (January 2022)](/archive/podcast-cdns-by-episode-share-january-2022/)
 - [Podcast Host Rankings by Episode Share (December 2021)](/archive/podcast-cdns-by-episode-share-december-2021/)
 - [Podcast Host Rankings by Episode Share (November 2021)](/archive/podcast-cdns-by-episode-share-november-2021/)
 - [Podcast Host Rankings by Episode Share (October 2021)](/archive/podcast-cdns-by-episode-share-october-2021/)
 - [Podcast Host Rankings by Episode Share (September 2021)](/archive/podcast-cdns-by-episode-share-september-2021/)

{{% funding %}}

---
*[Modify](https://github.com/skymethod/livewire-web/blob/master/content/posts/podcast-cdns-by-episode-share.md) this page, [Discuss](https://github.com/skymethod/livewire-web/discussions) this page*

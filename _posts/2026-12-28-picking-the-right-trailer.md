---
layout: post
title: "Picking the Right Movie Trailer Is Harder Than It Looks"
description: 'Endless Trailers just plays movie trailers back to back. "Just play the trailer" turned out to be a ranking problem: teasers, ASL and vertical cuts, "trailer tomorrow" promo clips, and knowing when to give up and ask YouTube. Here is how it picks one now.'
---

<div id="top"></div>

> "In a world..."
>
> Don LaFontaine, probably several thousand times

[Endless Trailers](https://endlesstrailers.web.app) is one of the side projects on my site. You pick some filters (genres, years, ratings, a streaming service, whatever) and it plays movie trailers back to back until you tell it to stop. I made the first version in 2016, and earlier this month I spent a while making it actually pick the right trailer.

That last part sounds like it should be the easy part. It's a trailer site. You find the movie, you play the trailer. But it turns out "the trailer" isn't really one thing. A big movie has a dozen videos attached to it by the time it comes out: teasers, a couple of main trailers, sign language versions, vertical cuts for phones, IMAX spots, and little clips that exist only to tell you the real trailer is coming tomorrow. So picking one is a ranking problem (which I happily ignored for about ten years). I'll be walking through how it picks one now.

* [How it used to work](#how-it-used-to-work)
* [TMDB already knows the videos](#tmdb-already-knows-the-videos)
* [What real data looked like](#what-real-data-looked-like)
* [Trailer tomorrow](#trailer-tomorrow)
* [Ranking the rest](#ranking-the-rest)
* [When to ask YouTube](#when-to-ask-youtube)
* [Searching for the movie in the first place](#searching-for-the-movie-in-the-first-place)
* [What I'd do differently](#what-id-do-differently)
* [Sources](#sources)

## How it used to work

The 2016 version didn't pick anything. It took the movie title, added the word "trailer", asked YouTube for one result, and played whatever came back:

{% highlight js %}
var request = gapi.client.youtube.search.list({
    q: q + queryAddon,  // " trailer", plus an actor if you filtered by one
    part: 'snippet',
    type: "video",
    maxResults: 1
});
{% endhighlight %}

Honestly, this worked better than it had any right to. YouTube's search is very good at "movie name trailer". But it also meant every single trailer cost a YouTube search, and there was nothing stopping the top result from being a reaction video, a fan-made trailer, or the trailer for a different movie with a similar name.

The bigger problem today is the cost. As of this writing, a project using the YouTube Data API gets a default of [100 `search.list` calls a day](https://developers.google.com/youtube/v3/determine_quota_cost). Not 100 per user. 100 total, for the whole site. A site whose entire job is to play a new trailer every two minutes can't spend a search on every one.

## TMDB already knows the videos

When I rebuilt the site this year, the first fix was to stop searching for trailers at all when I didn't need to. [TMDB](https://www.themoviedb.org/), where all the movie data comes from, already keeps a list of videos for each movie, and the details request can bring them back in the same call with `append_to_response`:

{% highlight js %}
return await tmdb(`/movie/${movie.id}`, {
    language: "en-US",
    append_to_response: "videos,release_dates,credits",
});
{% endhighlight %}

Each video has a YouTube key, a type (`Trailer`, `Teaser`, `Clip`, `Featurette` and so on), an `official` flag, and a publish date. So my first attempt was what you'd probably write too: sort by type, trailers first, then teasers, official before unofficial, and take the top one. YouTube search was only a fallback for movies with nothing usable on TMDB.

That worked for a while! Then I started actually watching what it played.

[back to top](#top)
{: .back-top}

## What real data looked like

The first thing I learned is that TMDB lists videos in no useful order. "Take the first trailer" could mean the first one somebody added, which for an older movie might be a 4K re-release trailer from last year instead of the original.

The second thing I learned is that there's no good way to test this with made-up data. When you picture a movie's videos, you picture nice clean names like "Official Trailer" and "Teaser". Real movies do not have those. The cloud sandbox my agents work in can't reach TMDB, so I had an agent run the site's own picking code against live TMDB data from my PC instead: search for a list of real movies, print every video TMDB has for each one, and mark which one the site would pick. (A tiny Node script that loads `scripts.js` into a `vm` context, nothing fancy.)

It did not go great. Even with the newest official trailer winning, and the "trailer tomorrow" clips already filtered out (more on those below):

* **Godzilla x Kong: Supernova** only had a social spot called "Now in Production". No trailer at all.
* **Dune: Part Two** picked an IMAX re-release spot instead of one of the main trailers.
* **Superman** (2025) picked the ASL (American Sign Language) version of the trailer.
* **Final Destination Bloodlines** picked the vertical cut.

None of these are wrong exactly. The ASL trailer is a real, official trailer for the movie, and it should exist. It just isn't the one most people expect to see when they hit play. TMDB's own [contribution guidelines](https://www.themoviedb.org/bible/movie/59f3b16d9251414f2000000a) explain a lot of this: "Teaser" is the bucket for shorter promos and TV spots, and even for the little clips that promote an upcoming trailer. So I can't really blame TMDB here. I was just asking the type field to do too much.

[back to top](#top)
{: .back-top}

## Trailer tomorrow

The first category I dealt with was the clips that aren't trailers at all. Studios post short things like "Teaser Trailer Tomorrow" or "Trailer drops Friday" a day or two before the real trailer, and TMDB files them as teasers. If the real trailer hasn't been added yet, the "trailer tomorrow" clip is suddenly the best thing on the list.

So those get thrown out completely. The trick is matching them without throwing out real trailers by accident. "The Tomorrow War – Official Trailer" has "tomorrow" in it. "Final Trailer \| In Theaters Friday" has a day of the week in it. Both are real trailers. The rule that ended up working is that the timing words have to follow "trailer" or "teaser" directly, like "Trailer Tomorrow" or "Teaser Drops Friday":

{% highlight js %}
const DAY = "(?:mon|tues|wednes|thurs|fri|satur|sun)day";
const PROMO_CLIP = new RegExp(
    "\\b(?:trailers?|teasers?)\\b(?:\\W+(?:" +
        "(?:drops?|dropping|arrives?|out|lands?|premieres?|debuts?)\\W+(?:tomorrow|tonight|today|soon|this\\W+week|(?:on\\W+)?" + DAY + ")" +
        "|coming\\W+(?:tomorrow|tonight|this\\W+week|(?:on\\W+)?" + DAY + ")" +
        "|tomorrow|tonight|soon|(?:on\\W+)?" + DAY +
        "|in\\W+\\d+\\W+(?:days?|hours?)" +
        "|reveal|announcement|countdown" +
    ")|\\s+(?:is\\s+)?coming\\W+soon\\b(?!\\W+(?:to|in|on)\\b))\\b", "i");
{% endhighlight %}

The last line is for "Trailer Coming Soon" clips, and it's pickier than the rest on purpose, since "coming soon" shows up in real trailer names too. It only counts when nothing but spaces (or an "is") sits between "trailer" and "coming", so "Official Trailer \| Coming Soon" stays a trailer, and it doesn't count when "soon" is followed by "to", "in" or "on", because "Official Trailer Coming Soon to Theaters" is about the movie coming, not the trailer.

The movie's own title also gets cut out of the video name before checking, so a movie with "Tomorrow" or "Friday" in its name can't trip it. I'm not going to pretend that regex is pretty, but it reads top to bottom as a list of the ways studios announce trailers, which is probably the best I can hope for (until a studio invents a new way to say "tomorrow").

[back to top](#top)
{: .back-top}

## Ranking the rest

Everything that survives gets a tier. Lower is better:

* **0:** a main trailer. TMDB says it's a trailer, the name actually says "trailer" or "teaser", and it isn't an alternate cut.
* **1:** an alternate cut of a trailer (sign language, vertical, captioned, audio described, dubbed, subtitled, a foreign language version, IMAX or 4K, a remaster, an anniversary re-release), or a "trailer" that never calls itself one.
* **2:** a teaser that calls itself one, like "Official Teaser" or "Teaser Trailer".
* **3:** any other teaser, including alternate cuts of teasers. These are usually social spots like "Now in Production" or "In Theaters Friday".
* **9:** not a trailer at all, so it's out.

{% highlight js %}
function trailerTier(v, movieTitle) {
    if (v.site !== "YouTube" || !v.key) return 9;
    if (v.type !== "Trailer" && v.type !== "Teaser") return 9;
    if (isPromoClip(v, movieTitle)) return 9;
    let name = (v.name || "").toLowerCase();
    const title = (movieTitle || "").toLowerCase().trim();
    if (title) name = name.split(title).join(" "); // "The Spanish Princess" isn't a Spanish dub
    // A "Trailer" that doesn't call itself one ("Tickets on Sale Now") is a spot, not the trailer
    if (v.type === "Trailer") return TRAILER_VARIANT.test(name) || !/\b(trailer|teaser)\b/.test(name) ? 1 : 0;
    if (TRAILER_VARIANT.test(name)) return 3;
    return /\b(trailer|teaser)\b/.test(name) ? 2 : 3;
}
{% endhighlight %}

Two small details in there took a couple of rounds to get right. The first is cutting the movie title out again before looking for variant words, because otherwise any movie with "Spanish" or "French" in its name gets all of its trailers treated as dubs. The second is the "Tickets on Sale Now" case. TMDB sometimes files a ticket spot as a `Trailer`, so a "trailer" whose name never says trailer or teaser gets bumped down to the alternate tier.

After that, picking is a sort. If the movie has any official videos, unofficial ones are ignored. Then it's lowest tier first, and newest first within a tier. The newest main trailer is usually the final trailer, which is the one closest to the actual movie.

There's one more exception. Sometimes a TMDB entry gets reused for a new campaign (a sequel, say) and the newest thing on it is a teaser that came out long after the last trailer. In that case the old trailer is technically "better" but it's for the wrong campaign, so a real teaser that's more than six months newer than the best trailer wins:

{% highlight js %}
const newerTeaser = pool.filter((v) => tier(v) === 2).sort((a, b) => time(b) - time(a))[0];
const SIX_MONTHS = 182 * 24 * 3600 * 1000;
if (newerTeaser && time(newerTeaser) - time(best) > SIX_MONTHS) best = newerTeaser;
{% endhighlight %}

Why six months? Honestly, it's a judgment call. A normal teaser-then-trailer run shouldn't trip it, but a new campaign should.

[back to top](#top)
{: .back-top}

## When to ask YouTube

Ranking fixed Superman, Dune and Final Destination. It did nothing for Supernova, because the best thing TMDB had was a tier 3 social spot. When that happens, it's often because a brand-new trailer is already on YouTube and TMDB just hasn't added it yet.

That's the one case where spending a YouTube search is worth it. If the best TMDB pick is tier 2 or better, the site plays it and YouTube never hears about it. If it's tier 3 or there's nothing at all, it searches YouTube for "title year official trailer", and only falls back to the social spot if YouTube comes up empty:

{% highlight js %}
async function findTrailer(movie, details) {
    const results = (details && details.videos && details.videos.results) || [];
    const pick = pickTrailerDetail(results, movie.title);
    if (pick && pick.tier <= 2) return pick.video.key;
    const found = await youtubeTrailer(movie);
    return found || (pick ? pick.video.key : null);
}
{% endhighlight %}

With only 100 searches a day, the fallback has to be careful about wasting them:

* Once a search gets a real answer, it's cached for the rest of the visit. Skip back to a movie and it doesn't search again.
* If a search couldn't run at all (the API key hadn't loaded yet, or a network error), nothing gets cached, so it gets another try later instead of remembering "no trailer" forever.
* If YouTube says the quota is used up or the key was refused (a 403 or 429), searching turns off for the rest of the visit. Every movie after that just uses the best TMDB pick instead of failing one by one.

Getting the fallback to fire reliably took one more round. The first version used Google's older `gapi` client library, and the API key comes from Firebase Remote Config, which can show up a moment after the page loads. Open a shared link straight to a brand-new movie and the search could fire before the key existed, fail, and quietly give up. Now it's a plain `fetch` to the [Data API's REST endpoint](https://developers.google.com/youtube/v3/docs/search/list) that waits up to eight seconds for the key before deciding there isn't one.

[back to top](#top)
{: .back-top}

## Searching for the movie in the first place

All of that assumes the site found the right movie. Endless Trailers also has a search box, and the thing people paste into a trailer search box is, of course, a YouTube title. Something like:

{% highlight text %}
Godzilla x Kong: Supernova – Official Teaser Trailer #2 (2027) HD
{% endhighlight %}

TMDB has no idea what to do with that. So the search strips out words that are almost never part of a movie's name (official, teaser, trailer, HD, 4K, "#2", "Trailer 3", "Final Trailer"; sorry, *Trailer Park Boys*), pulls out a year in parentheses, and searches with what's left. A second, looser list of words like "final", "movie" and "new" on their own only gets stripped if the first try finds nothing, because those can be part of a real title. *Final Destination* and *Scary Movie* would both like a word.

Bare years are the same kind of trap. "(2027)" is a release year, but *1917* and *Blade Runner 2049* need their numbers. A bare year stays in the search and only gets tried as a release year if the full title finds nothing.

Then it picks from TMDB's results: an exact title match first (popularity breaks ties), then the same match ignoring a leading "the", "a" or "an" so "minecraft movie" finds *A Minecraft Movie*, and finally the newest movie that has every search word in its title and isn't totally obscure. That rule is how "godzilla x kong" lands on the upcoming sequel instead of the 2024 one. If none of that works, it just trusts TMDB's first result.

[back to top](#top)
{: .back-top}

## What I'd do differently

Looking back, the main mistake was trusting a type field to mean what I wanted it to mean. `Trailer` on TMDB means "a video someone filed as a trailer", and the people filing it are doing their best with a huge, messy catalog. What actually helped was getting real data in front of the code early and often, way more than any one regex. Every bad pick above came out of a run against live TMDB data, not from imagining what the data looked like.

I'd also love to not need any of the name matching. If TMDB had a field for "this is the ASL cut" or "this is a vertical cut", tier 1 would be one line. Until then, the list of variant words is going to keep growing every time a studio comes up with a new kind of cut.

And there are still misses. Studios name things in creative ways, and the next big movie will probably have a video called something I haven't thought of. But it's much better than it was, and it only spends a YouTube search when TMDB comes up short (we'll see if 100 a day holds up). Go [watch some trailers](https://endlesstrailers.web.app) and let me know what it gets wrong. The code is all [on GitHub](https://github.com/JoshWein/EndlessTrailers).

[back to top](#top)
{: .back-top}

## Sources

* [Endless Trailers](https://endlesstrailers.web.app) and its [source on GitHub](https://github.com/JoshWein/EndlessTrailers)
* [Don LaFontaine](https://en.wikipedia.org/wiki/Don_LaFontaine), Wikipedia
* [Quota costs](https://developers.google.com/youtube/v3/determine_quota_cost), YouTube Data API
* [Search: list](https://developers.google.com/youtube/v3/docs/search/list), YouTube Data API
* [Movie videos](https://developer.themoviedb.org/reference/movie-videos) and [append to response](https://developer.themoviedb.org/docs/append-to-response), TMDB API docs
* [Movie contribution bible: videos](https://www.themoviedb.org/bible/movie/59f3b16d9251414f2000000a), TMDB

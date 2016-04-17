## [from msg dated 18-3-16]
To summarise where we were up to:
I'm still keen to be able to use different categories for the filtertag1=true and false sections of menu1 - ie. use filtertag1 in one menu, with separate categories for its upper and lower sections. A workaround could be to disable the filtertag1=false items and use secondmenu=true, which isn't the behaviour you get from filtertag1=none
Ideally I would also be able to specify the colours for each category.

The parameters doc reads well from title to stalemargin but I was initially confused by some of the naming, so wonder if expiredmargin would be better as deadlinemargin or similar. To compliment this, and as mentioned in London, I feel the mapinfo window's Future and Past deadlines may be better described as Active and Expired deadlines (especially as we can change the deadline tolerance such that a past deadline gets shown as active).

I believe my confusion described above stems from having 4 types of line (thick/thin, solid/dashed) and 5 ways to filer issues:
* Consultation, active deadline
* Consultation, expired deadline
* Consultation, no deadline - this is where I'd like to highlight proposals with no or a future consultation.
* General Issue, recent
* General Issue, stale

Following a good think there's quite a bit of text below, which can be summarised as:
I think there's a more intuitive way to use the four types of line,
I feel fresh but undated consultations/proposals should have a wide dashed line,
This requires code to assess freshness using stalemargin on most recent of: deadline (+tolerance); or most recent activity,
And the ability for code to use staleness to over-ride the filtertag effect, so old proposals/consultations are displayed as General Issues

Considering a would-be-campaigner's perspective, I believe these are the key categories:
* p1	Proposal with no consultations yet
* p2	Proposal with active consultation
* p3	Proposal with recently expired consultation or activity
* p4	Proposal with works onsite
* p5	Proposal that has been built
* p6	Proposal with stale consultation or activity
* p7	Proposal that has been dropped
* g1	General issues (problems or suggestions)

* p4 (works onsite) would have recent activity if a user updated the issue with a short message, so it'd become a p3
* p5 (built) and p7 (dropped) would become g1 if the group's admin removed the proposal/consultation tag.

This leaves: p1-3, p6 and g1

I believe some new code is required to differentiate between p1/p3 and p6, with the logic: 
p1 (no date) or p3 (recent) must be within stale margin of deadline (+tolerance) or most recent activity, else they become a p6.

p6 (stale proposal/consultation) could then be drawn the same way as a stale g1 - I feel these are the best two of the current 5 types to combine (currently p1 is combined with g1)

This allows the four line types to be used as below.

Wide + solid = live consultation, so act now:
p2

Wide + dashed = active LA proposal, so of interest:
p1 or p3 and newer than stale margin on deadline (+tolerance) or most recent activity

Thin + solid = recently built, dropped or discussed, so of interest:
g1 newer than stale margin on deadline (+tolerance) or most recent activity

Thin + dashed = stale issue, so of less interest:
p6 or g1 older than stale margin on deadline (+tolerance) or most recent activity

A final aside with apologies if this confuses the above - instead of the pre-set stalemargin and showstale=true/false parameters, might a future version be able to have a live user controlled slider for stalemargin?
I appreciate similar would already be possible if a slider controlled a variable before the map was loaded - I'm wondering if it could be done 'live' ie within the map without reloading it every time the slider is changed. This could remove the need for the two types of line (solid/dashed) for g1 items, as the user could slide the bar to see when something got old, so solid/dashed would become shown/hidden. Perhaps I'm raising this now as even if the slider technology isn't currently readily available it'd be good to stay mindful of this when considering how to group data before it's used by the map. It could also facilitate a pre-set and/or slider option for: show the last X stale issues, rather than stale relating to a fixed date - if all the data within the bbox must be processed before it's sent to the map, could it be sorted by freshness and given a stale factor of -1 (future consultation) or X days (0 to whatever), to enable such features now or later.

I suspect not all of this message will makes sense so am willing to chat through anything you're not able to decipher, or are not sure about.

ps I notice the API 'Other' request got a prompt fix in github - I'm now even more keen for them to push recent changes through to master!
## [Wahaca discussion 7-4-16]
* Would like the second menu to be related to a separate set of tags, e.g. using parameters:
 * menu/filter=xxx _or_ menu/filternot=yyy
 * menu1tags -> as now
 * menu1tags1 -> just the tags for the upper part of menu1
 * menu1tags2 -> use for the lower part of menu1 (or ommit the lower part if no instances of the tags)
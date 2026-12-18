The following is a collection of requirements / thoughts about the system that will be built. They are in no particular order, yet, and this currently serves more as a collection of post-its than a coherent document. That will be fixed, later.

## Requirements:
1. Reasonably simple, provable encryption. 
    (Is PQ really a concern here?)
1. Both keys and attestations have lifetimes. 
    (since attestations are based on keys)
1. Trust is tree based, should be easy to cut off a branch at a point of mistrust. 
1. People will make mistakes. Trust should carry a grade that peers specify. 
    (Also incentivises people to recommend high quality)
1. Multi point publication 
    (not everyone has a website or access to DNS).
1. This is about identification, not authorization. 
    (There can be auth-like elements, but this is mostly about "This is really me, I vouch for these people." Getting into auth about "You're only allowed to use this permission for this long for this reason" gets REALLY complicated REALLY fast and is more a tiger trap than a rabbit hole)
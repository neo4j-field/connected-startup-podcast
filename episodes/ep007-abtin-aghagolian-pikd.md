# Episode 007 — Dr. Abtin Aghagolian, Pikd

**Air date:** December 17, 2026  
**Guest:** Dr. Abtin Aghagolian, Co-Founder & CTO, Pikd

---

## Watch & Listen

- **YouTube:** [Watch on YouTube](https://www.youtube.com/watch?v=ns6aeWfbcxE)
- **LinkedIn:** [Watch on LinkedIn](https://www.linkedin.com/events/7538295894874648576/)

---

## About Dr. Abtin Aghagolian

Dr. Abtin Aghagolian is Co-Founder & CTO of Pikd, a London spatial computing company that anchors digital experiences to real places. Before Pikd he founded a venture studio and shipped eleven platforms. He first came across graph databases while studying Computer Science at the University of St Andrews, holds a DBA from the University of Tehran, and has a UK patent pending for privacy-preserving augmented reality.

---

## About Pikd

Pikd is a London spatial computing company that anchors digital experiences to real places, with its location layer running on Neo4j. Pikd has placed over 235,000 geo-located digital assets across the UK, Kazakhstan and Nigeria, in campaigns for brands including Red Bull, Burger King and FC Kairat and with partners such as the London Design Biennale and the Central District Alliance.

This December Pikd is bringing part of central London's Christmas lights to life as an interactive trail.

- **Website:** [pikd.app](https://pikd.app)

## Episode Summary

Dr. Abtin Aghagolian, co-founder and CTO of Pikd, explains how his team's augmented reality platform, which sends people to real-world interaction points for brands, outgrew Postgres and PostGIS as campaign rules stacked up, until a big campaign took the servers down on a sunny day in London. A DevOps engineer's suggestion of a graph database brought back what he first learned about Neo4j at St Andrews in 2016, and after a round of benchmarking Pikd now keeps its relational data in Postgres and uses Neo4j for the question at the heart of the app: what is near this user that is meant for them. Abtin also covers the next stage, a graph of how streets, shops, counters and objects relate so a machine can "read the room", a privacy-first approach built on on-device AI and attestations, and the Christmas lights trail Pikd runs with the Central District Alliance in London.

---

## Topics Covered

- Abtin's path to Pikd: a family of advertisers, a socially responsible marketing platform, then NFT and airdrop platforms. When the on-chain side proved too much friction, the team ripped it out, built on the location layer, added spatial elements and became a platform for spatial interactions for brands
- What Pikd is: a device-agnostic augmented reality platform where people walk to interaction points, and geofencing and proximity rules unlock an AR experience through their phone camera. Brands use it to drive footfall or keep fans engaged between games, with gamification aimed at driving an action rather than eliciting a reaction
- Why in-person brand experiences are valuable but, until now, neither scalable nor measurable, and how Pikd adds the scale and measurability of digital
- The original stack: Postgres with PostGIS for location. As rules multiplied (what makes a campaign interesting, playing together, competing, advancing to the next stage), a big campaign's servers went down, with many round trips to the database for every rule check. Abtin concedes the infrastructure probably wasn't optimised either
- The graph moment: first meeting Neo4j in his second year at St Andrews in 2016 and not seeing a use for it, then a DevOps engineer telling him that no amount of optimisation would help unless they kept adding resources, and suggesting a graph database. Ten years later, it "was quite dear to my heart". The move began with a series of benchmarks rather than a leap
- A split architecture: Postgres, with more than 100 tables covering brands, campaigns, challenges, assets, users, co-creation and competition rules, and rewards from vouchers to NFC passes in digital wallets, stays the relational source, while the graph answers one question quickly: what is near me that is meant for me. The answer differs for the person standing next to you, so it can't be cached
- Stage one of the migration: getting the closest relevant items back to the user faster, with much better results under concurrency than the previous stack, starting in October
- Stage two: using the graph for geospatial intelligence, modelling how the street, the shop, the counter and the object on the first shelf relate to one another so AI can be deployed on top. Getting it wrong has real costs, such as "spatial squatting", where a digital item lands on someone's property, or sending people somewhere they shouldn't go
- Privacy and ethics: Pikd doesn't collect the camera feed, a position that can upset investors in a market where that data is valuable. The next generation layers on-device AI, zero-knowledge proofs and transmitted attestations, with the graph built from the attestations sent from the client side
- The Christmas lights trail: a partnership with the Central District Alliance, the business improvement district around Holborn, Farringdon and Clerkenwell. People download the CDA Club app, open Trails and follow a map of the lights, scanning stars to collect artifacts and win prizes, with a short video shown on air. It runs through early January
- Pikd's shift from running experiences on its own paid platforms to being a technology layer that partners integrate into their own apps
- The reward economy: Abtin's view that physical rewards haven't been revolutionised since coupon.com, and that businesses can turn customers into "micro ambassadors" through gamification
- Where Pikd is going: getting a machine to read the room the way a person does, understanding who and what is present and how it relates. Marketing is the first use case that pays for the technology, and going beyond geospatial and visual positioning to understanding each object and the relationships between objects is, in Abtin's words, a graph
- Abtin's advice to founders: this is the best time to be building, so ship now and ship fast, and don't bother with stealth
- Where to find Pikd: it is on Google Play and the App Store, available in three countries, and Abtin offered the host a special demo
- The host's closing plug for the Neo4j Startup Program: free credits, co-marketing opportunities and tech support from his team

## Links Mentioned

- **Pikd:** [pikd.app](https://pikd.app)
- **CDA Club app** — the Central District Alliance's app, home of the Christmas lights trail, available on Google Play and the App Store
- **Neo4j Startup Program:** [neo4j.com/startup-program](https://neo4j.com/startup-program/)

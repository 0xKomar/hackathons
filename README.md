# Igor Komar · Hackathons 2026

I build interfaces for decisions people make in the moment. What just happened in a video? Should I lock this workstation? Which neighbourhood makes a new commute manageable?

[![Muutto comparing neighbourhoods for a move to the Helsinki region](https://raw.githubusercontent.com/0xKomar/muutto/main/docs/commute.jpg)](https://github.com/0xKomar/muutto)

*Inside [Muutto](https://github.com/0xKomar/muutto), our second-place entry in Exa’s Internet Butler challenge at Junction. The map and comparison table turn a workplace and a housing budget into a shortlist of neighbourhoods.*

## Six awards at five events

| Project | Event | Result | What we demonstrated |
| --- | --- | --- | --- |
| [breLock](https://github.com/0xKomar/brelock-putcyberdays) | PUTCyberDays · Poznań | **1st place** | A BLE tag triggers a workstation lock when the user walks away. |
| [bosCart](https://github.com/0xKomar/hackathonstartwarsaw) | OpenAI × START Warsaw | **1st · Boski challenge** | A shopper describes an item, compares offers and follows an agent through checkout. |
| [Beavin](https://github.com/0xKomar/munich-hackathon-tum) | European Hackathon League · Munich | **3rd · Cognition challenge** | An ESP32 display makes a network alert visible on the factory floor. |
| [Sight to Sound](https://github.com/0xKomar/google_hackathon_t4) | Google Student AI Hackathon · Warsaw | **1st place** | A Chrome extension narrates scenes between lines of dialogue and takes spoken questions. |
| [OtaPath](https://github.com/0xKomar/OtaPath) | Junction · Espoo | **Best Use of ElevenLabs** | A walking companion combines narration, location and memory prompts. |
| [Muutto](https://github.com/0xKomar/muutto) | Junction · Espoo | **2nd · Exa Internet Butler** | A relocation assistant compares commutes, finds homes and drafts applications. |

## Selected contributions

- **From hardware to a readable alert.** In Munich I built the [ESP32-S3 display interface](https://github.com/0xKomar/munich-hackathon-tum/commit/9a0006a) and [sensor-to-OLED bridge](https://github.com/0xKomar/munich-hackathon-tum/commit/5c6d6a5). A missing signal has its own state so it cannot be mistaken for an all-clear.
- **Voice and accessibility.** For Sight to Sound I added [scene-level questions and live voice support](https://github.com/0xKomar/google_hackathon_t4/commit/92a7730). A viewer can pause and ask about an object or action at that point in the video.
- **Product interfaces.** I worked on [shopping and account personalization](https://github.com/0xKomar/hackathonstartwarsaw/commit/70f6add) for bosCart and published the [breLock demo site](https://github.com/0xKomar/stronabrelock). The [later breLock prototype](https://github.com/0xKomar/brelok) adds motion sensing to the original proximity signal.
- **Transit data.** For UrbanFlow I connected [GTFS Realtime vehicle updates](https://github.com/0xKomar/TBN/commit/7e2709c) to the backend and added the [dispatch decision module](https://github.com/0xKomar/TBN/commit/ce3a935).

## OtaPath and VCScout in use

<p align="center">
  <a href="https://github.com/0xKomar/OtaPath"><img src="https://raw.githubusercontent.com/0xKomar/OtaPath/main/docs/screenshots/patient-explore.png" width="22%" alt="OtaPath walking map on a phone"></a>
  <a href="https://github.com/0xKomar/vcscout"><img src="https://raw.githubusercontent.com/0xKomar/vcscout/main/docs/screenshots/relationship-graph.png" width="74%" alt="VCScout investor relationship graph"></a>
</p>

For [OtaPath](https://github.com/0xKomar/OtaPath/commit/d665b65), I published the app and its video demo together. Walkers explore nearby places on a map. In [VCScout](https://github.com/0xKomar/vcscout/commit/135c216), I built a graph that lets founders trace possible introductions to investors. Both screenshots use demo data.

## More prototypes

| Project | What to try |
| --- | --- |
| [UrbanFlow](https://github.com/0xKomar/TBN) | Inspect public transport operations in Kraków and explore the decision logic behind dispatch recommendations. |
| [Splot](https://github.com/0xKomar/splot) | Trace a journal entry back through sleep and activity records in a synthetic calendar. |
| [VCScout](https://github.com/0xKomar/vcscout) | Start with a company description and explore funding paths and possible introductions. |
| [Equal Care](https://github.com/0xKomar/equal-care) | Compare cancer screening indicators across 23 Finnish counties and follow each figure to its source. |
| [Taimi](https://github.com/0xKomar/junction-2026-spankki) | Simulate six months of spending changes in a garden that reflects a household budget. |
| [Zapytaj Poznań](https://github.com/0xKomar/zapytaj-poznan) | Investigate a road safety question through a map, public data and clearly marked simulations. |

[![Zapytaj Poznań showing the evidence behind a traffic safety question](https://raw.githubusercontent.com/0xKomar/zapytaj-poznan/main/docs/srodka.png)](https://github.com/0xKomar/zapytaj-poznan)

*Fabryka PIAST AI, Poznań. The prototype identifies missing measurements before recommending a change to a cycle crossing.*

The results above belong to the teams. Forks retain the original contributors and commit history. The linked contributions describe my own work.

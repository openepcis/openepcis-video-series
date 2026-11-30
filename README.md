<div align="center">
  <img src="https://openepcis.io/img/openepcis-logo.svg" alt="OpenEPCIS logo" width="20%">

  [![GitHub Stars](https://img.shields.io/github/stars/openepcis/openepcis-video-series?style=social)](https://github.com/openepcis/openepcis-video-series)
</div>

<h1 align="center">OpenEPCIS Video Series: Learn GS1 EPCIS with Open-Source Tools</h1>

A weekly video series on GS1 EPCIS, the Core Business Vocabulary (CBV) and the Digital Product Passport (DPP). Each episode explains one topic in plain words and shows it live in the open-source OpenEPCIS tools.

This repository holds the slides, links and short notes for every episode.

## Who it is for

Developers, supply chain and traceability teams, and anyone who has to send or receive EPCIS data and wants a practical start. No prior EPCIS knowledge is needed for the first episodes.

## Episodes

| # | Topic | Recording Date | Tools shown | Slides | Video |
|---|-------|-------------|-------------|--------|-------|
| 1 | GS1 EPCIS and OpenEPCIS: what a supply chain event is | 14 October 2026 | Event Data Designer, Format Converter | [PPTX](slides/openepcis-video-series-ep01-gs1-epcis-and-openepcis.pptx) | [Episode-1 on Youtube](https://www.youtube.com/watch?v=YyFLzCEuPa0) |
| 2 | Identifiers and GS1 Digital Link | 21 October 2026 | Event Data Generator, Format Converter | [PPTX](slides/openepcis-video-series-ep02-identifiers-and-gs1-digital-link.pptx) | [Episode-2 on Youtube](https://www.youtube.com/watch?v=c8tV7OA3Rqs) |
| 3 | The Five EPCIS Event Types | 28 October 2026 | Event Data Designer, Format Converter | [PPTX](slides/openepcis-video-series-ep03-the-five-epcis-event-types.pptx) | [Episode-3 on Youtube](https://www.youtube.com/watch?v=UAVOb6c8qCA) |
| 4 | CBV and Master Data: Speaking the same language | 11 November 2026 | Event Data Generator, Format Converter | [PPTX](slides/openepcis-video-series-ep04-cbv-and-master-data.pptx) | [Episode-4 on Youtube](https://youtu.be/71CMkEDshP0?si=rXVyneB3RZG_Ogi8) |
| 5 | XML or JSON? | 18 November 2026 | Event Data Generator, Format Converter | [PPTX](slides/openepcis-video-series-ep05-xml-or-json.pptx) | [Episode-5 on Youtube](https://www.youtube.com/watch?v=AXo6tbS-FKI) |
| 6 | EPCIS Event Validation and Partner Profiles | 25 November 2026 | Event Data Viewer, Profile Checker | [PPTX](slides/openepcis-video-series-ep06-validation-and-partner-profiles.pptx) | [Episode-6 on Youtube](https://www.youtube.com/watch?v=o9pGz_A1uek) |
| 7 | One Event, One Fingerprint | 02 December 2026 | Event Hash Generator | [PPTX](slides/openepcis-video-series-ep07-event-hash-and-duplicates.pptx) | [Episode-7 on Youtube]() |

## Tools used

### Episode - 1: GS1 EPCIS and OpenEPCIS: what a supply chain event is
- [EPCIS Event Data Designer](https://tools.openepcis.io/ui/event-data-designer)
- [GS1 EPCIS standard](https://ref.gs1.org/standards/epcis/)
- [GS1 CBV standard](https://ref.gs1.org/standards/cbv/)
- [EPCIS Browser](https://ref.gs1.org/epcis/)
  

### Episode - 2: Identifiers and GS1 Digital Link
- [EPCIS Event Data Generator](https://tools.openepcis.io/ui/event-data-generator)
- [EPCIS Format Converter](https://tools.openepcis.io/ui/format-converter)
- [Barcode size estimator by Mark](https://gs1.github.io/moduleCount/)


### Episode - 3: The Five EPCIS Event Types
- [EPCIS Event Data Designer](https://tools.openepcis.io/ui/event-data-designer)
- [EPCIS Format Converter](https://tools.openepcis.io/ui/format-converter)
  

### Episode - 4: CBV and Master Data: Speaking the same language
- [EPCIS Event Data Generator](https://tools.openepcis.io/ui/event-data-generator)
- [GS1 CBV standard](https://ref.gs1.org/standards/cbv/)
- [CBV Browser](https://ref.gs1.org/cbv/)
- [Masterdata Standard](https://ref.gs1.org/standards/epcis/#page=33)
- [Masterdata](https://openepcis.io/docs/platform-overview/modules/masterdata/)

### Episode - 5: XML or JSON?
- [EPCIS Event Data Generator](https://tools.openepcis.io/ui/event-data-generator)
- [EPCIS Format Converter](https://tools.openepcis.io/ui/format-converter)
- [EPCIS 2.0 changes](https://ref.gs1.org/standards/epcis/#page=14)
- [Read more on Format Converter](https://openepcis.io/docs/format-converter)
- [Read more on Version Transformer](https://openepcis.io/docs/version-converter)
- [JSON-LD Playground](https://json-ld.org/playground/next/) Note: This tool is developed and maintained by JSON-LD community and not part of OpenEPCIS

### Episode - 6: EPCIS Event Validation and Partner Profile
- [EPCIS Profile Checker Docs](https://openepcis.io/docs/profile-checker)
- [EPCIS Event Data Viewer](https://tools.openepcis.io/ui/view-event-data)
- [EPCIS Profile Checker](https://profile-checker.openepcis.io/)
- [EPCIS Profile Builder](https://profile-checker.openepcis.io/profile-builder)
- [EPCIS Profile Validator](https://profile-checker.openepcis.io/event-validator)
- [EPCIS Snippet Search](https://profile-checker.openepcis.io/snippet-search)
- [EPCIS Validation Service](https://github.com/openepcis/openepcis-document-validation-service)
- [EPCIS Snippet Web](https://github.com/openepcis/openepcis-snippet-web)
- [EPCIS Event Sentry](https://github.com/openepcis/openepcis-event-sentry)

### Episode - 7: One Event, One Fingerprint, EPCIS Event Hash ID
- [GS1 CBV documentation on EPCIS Event Hash ID]([https://tools.openepcis.io/ui/view-event-data](https://ref.gs1.org/standards/cbv/2.0.0/#page=93))
- [OpenEPCIS Event Hash Generator documentation](https://openepcis.io/docs/event-hash-generator)
- [OpenEPCIS Event Hash Generator tool](https://tools.openepcis.io/ui/event-hash-generator)
- [OpenEPCIS Event Hash Generator API](https://tools-dev.openepcis.io/q/swagger-ui/index.html#/Event%20Hash%20Generator)
- [Python implementation of Hash Generator](https://github.com/RalphTro/epcis-event-hash-generator)

## Related

- [OpenEPCIS Tools](https://tools.openepcis.io/): event generator, format converter, event hash generator
- [EPCIS Profile Checker](https://profile-checker.openepcis.io) : check events against the rules agreed with a trading partner
- [Digital Product Passport guide](https://openepcis.io/docs/digital-product-passport)
- [OpenEPCIS](https://openepcis.io)
- [benelog](https://benelog.com)
- [GS1 EPCIS standard](https://ref.gs1.org/standards/epcis/)
- [GS1 CBV standard](https://ref.gs1.org/standards/cbv/)
- [OpenEPCIS on GitHub](https://github.com/openepcis)
- [benelog LinkedIn page](https://www.linkedin.com/company/benelog)

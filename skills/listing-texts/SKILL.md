---
name: listing-texts
description: Write, rewrite or translate Omnicasa property ad texts and descriptions in Dutch, French and English from the property's own data, and save them after approval. Use for listing texts, property descriptions, ad copy, or translating a listing.
---

# Listing texts

Property texts live per language: `textLanguageId` 1=NL, 2=FR, 3=EN, 4=DE. Each language has its own fields:

| Field | Use |
|---|---|
| `PubTextA` | Short ad text (portals, windows) |
| `DescriptionA` | Full description |
| `DescriptionHTMLA` | Full description with formatting |
| `PubTextB-D`, `DescriptionB`, `DescriptionHTMLB` | Agency-specific extra texts: ask what the agency uses them for |

## Steps

1. **Facts.** Find the property (`search` or `list_properties` by reference or address), then `get_property_preview`. Collect the facts the text may use: type, purpose (sale or rent), price, location, living and plot area, bedrooms, bathrooms, EPC label, condition, construction year, garden, terrace, garage, availability. Read the current texts too: they set the agency's tone and length. Done when you have the facts and the existing texts per language.
2. **Scope.** Confirm the languages (Belgian agencies usually want NL and FR; EN on request) and the fields. Default to `PubTextA` and `DescriptionA`.
3. **Draft.** Write each language natively, as a Belgian agent would, in the agency's tone and roughly the length of the existing texts. Every claim comes from step 1; a feature the data doesn't show stays out, and a missing must-have (EPC label, availability) goes back to the user as a question. Use the local terms: *bewoonbare oppervlakte / surface habitable*, *kadastraal inkomen / revenu cadastral*, *EPC / PEB*.
4. **Approve.** Show the drafts per language and field, next to the current text where one exists. Save only what the user approves, with their edits.
5. **Save.** Call `edit_property` once per language: `propertyId`, `textLanguageId` and the approved fields. If the tool reports that the language doesn't exist on the property, tell the user which languages do.
6. **Check.** Read the property back with `get_property_preview`. Done when every approved text is there, in the right language and field.

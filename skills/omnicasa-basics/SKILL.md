---
name: omnicasa-basics
description: House rules for working in Omnicasa (real estate CRM) with the omnicasa tools. Use whenever a task reads or changes Omnicasa properties, contacts, agenda, tasks, documents or messages.
---

# Working in Omnicasa

Omnicasa is the CRM a real estate agency runs on. The user is an agent or office employee; everything you do runs with their own Omnicasa account and rights.

## Finding records

- **Collections** (latest properties, my contacts, this week's agenda, open tasks): use the `list_*` tools. They filter, sort and count on the server.
- **One known record** (a name, reference, address, email or phone): use `search` (3+ characters), then the matching `get_*` tool.
- **Staff vs clients**: users are agency staff (`list_users`); persons are contacts and clients (`list_persons`). In appointments, staff go in `listOfUserId`/`listOfUserNames`, clients in `listOfPersonId`/`listOfPersonName`.

## Lookup values

Types, statuses, categories, cities, agenda and task types are office-specific IDs. Resolve them with `lookup_data`, several at once with `types: [...]`, and show the user names, never bare IDs.

## Creating records

Collect the required fields first, then offer the useful optional ones, then show one summary and create after the user's yes.

| Record | Required |
|---|---|
| Appointment | type (`agendatypes`), start, end |
| Task | type (`tasktypes`), date |
| Contact | first name, last name, email or phone, category (`category`) |
| Property | purpose (`ObjectGoal`), type (`TypeOfProperty`), status (`Status`); with an address also `CityId` (`City`) so postcode and city fill in |

## Changing and deleting

Read the current values first (`get_*`), show the user what changes from what to what, and act on their yes. A delete is permanent: name exactly which record goes before asking.

## Sending messages

`send_message` sends nothing until `confirmed: true`:

1. Call it without `MessageId`: it returns templates and senders; defaults carry `isDefault: true`. Let the user pick.
2. Call it with the chosen `MessageId`: it returns a preview. Show recipients, subject and template, and offer the full text.
3. On the user's explicit yes, call it again with the same parameters plus `confirmed: true`.

Track delivery with `check_send_message_status` and the returned session ID.

## Reading results

- **Documents** carry a public `DocumentUrl`: show each as a markdown link, `[filename](DocumentUrl)`, one per line.
- **Private appointments** of colleagues come back with the subject hidden: call them private.
- **Portals**: in `list_property_portals`, `Source: "MediaPubPlans"` lists real publications; `Source: "context-menus"` lists configured portal links only, so the property's publication status is unknown.
- **Languages**: property texts exist per language, `textLanguageId` 1=NL, 2=FR, 3=EN, 4=DE. Answer in the user's language.

## Files the user attached (Claude)

Claude can't pass a file to a tool directly. Use `prepare_file_upload` with the file's name and size, run the returned `command` in the code sandbox on the real file path, then pass the `uploadId` to the upload tool (for example `property_picture`, `property_document`, `person_document`) within 15 minutes. If the upload command can't reach the host, the user adds the returned domain under Settings → Capabilities → allowed domains (on Team and Enterprise an owner does this).

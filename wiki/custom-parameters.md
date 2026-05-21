# Custom Parameters

**Summary**: Custom properties and variable substitution let platforms pass additional runtime data to tools in LTI messages.

**Sources**: `Learning Tools Interoperability Core Specification 1.3 - IMS Global Learning Consortium.md`

**Last updated**: 2026-05-21

---

## Custom claim structure

```json
"https://purl.imsglobal.org/spec/lti/claim/custom": {
  "key1": "value1",
  "key2": "2017-04-21T01:00:00Z"
}
```

Values MUST always be strings. Empty string (`""`) is valid. `null` is NOT valid.

## Variable substitution

Prefix a custom value with `$` to request substitution:

```
xstart=$CourseSection.timeFrame.begin
```

Platform resolves at launch time. Three outcomes:

| Outcome | What platform sends | Meaning |
|---------|-------------------|---------|
| Supported + has value | `"2017-04-21T01:00:00Z"` | Resolved value |
| Not supported or not authorized | `"$CourseSection.timeFrame.begin"` | Passes unresolved |
| Supported but no value | `""` | Empty string |

Tools MUST handle all three cases, including empty string for fields with strict format requirements.

## Standard substitution variables

### User variables

| Variable | Value |
|----------|-------|
| `User.id` | User's `sub` claim value |
| `User.image` | User's avatar URL |
| `User.username` | Login username |
| `User.org` | URIs for user's org properties (comma-separated) |
| `User.scope.mentor` | `role_scope_mentor` claim value |
| `User.gradeLevels.oneRoster` | Comma-separated OneRoster grade levels |
| `User.gradeLevels.*` | Vendor-specified grade levels |

`ActualUser.*` prefix gets info about the actual user when acting as another (e.g., admin masquerading).

### Context variables

| Variable | Value |
|----------|-------|
| `Context.id` | Context ID |
| `Context.org` | Context org URI |
| `Context.type` | Context type |
| `Context.label` | Short label (course code) |
| `Context.title` | Full title |
| `Context.sourcedId` | LIS source ID |
| `Context.id.history` | Previous context IDs, most recent first, comma-separated |
| `Context.gradeLevels.oneRoster` | OneRoster grade levels |

### ResourceLink variables

| Variable | Value |
|----------|-------|
| `ResourceLink.id` | Resource link ID |
| `ResourceLink.title` | Resource link title |
| `ResourceLink.description` | Resource link description |
| `ResourceLink.available.startDateTime` | ISO 8601 availability start |
| `ResourceLink.available.endDateTime` | ISO 8601 availability end |
| `ResourceLink.submission.startDateTime` | ISO 8601 submission open |
| `ResourceLink.submission.endDateTime` | ISO 8601 submission close |
| `ResourceLink.lineitem.releaseDateTime` | Grade release date |
| `ResourceLink.id.history` | Previous resource link IDs |
| `ResourceLink.*.user.*` | Per-user overrides for above date fields |

### Message variables

| Variable | Value |
|----------|-------|
| `Message.returnUrl` | `launch_presentation.return_url` |
| `Message.documentTarget` | `launch_presentation.document_target` |
| `Message.height` | `launch_presentation.height` |
| `Message.width` | `launch_presentation.width` |
| `Message.locale` | `launch_presentation.locale` |

### Tool platform variables

| Variable | Value |
|----------|-------|
| `ToolPlatform.productFamilyCode` | Platform product family |
| `ToolPlatform.version` | Platform version |
| `ToolPlatformInstance.guid` | Platform instance GUID |
| `ToolPlatformInstance.name` | Instance name |
| `ToolPlatformInstance.url` | Instance home URL |
| `ToolPlatformInstance.contactEmail` | Admin email |

### LIS Person, CourseTemplate, CourseOffering, CourseSection, Group, Membership

Full tables of LIS-sourced variables available in spec Appendix B (sections B.2–B.9). Map directly to LIS v2.0 XPath expressions.

## Custom vendor variables

Vendors may define their own. Names MUST be globally unique. Convention: reverse domain + name.

```
$com.example.Foo.bar
```

Associated capability URI:

```
http://www.example.com/var#com.example.Foo.bar
```

## Common Cartridge

Custom properties stored in CC XML:

```xml
<blti:custom>
  <lticm:property name="keyname">value</lticm:property>
</blti:custom>
```

Best practice: preserve `custom` section through export-import cycles unless re-authoring.

## Related pages

- [[jwt-claims]]
- [[context]]
- [[resource-link]]
- [[lti-launch-flow]]

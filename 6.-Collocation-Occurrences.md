## Saving

When a transcript is saved, so are the collocations within it.
Collocation occurrences within transcripts are enclosed in curly braces:

```text
It's {pretty cool}. It's {pretty cool how you did that}.
```

Collocation occurrences are persisted to the database in a "find or create" manner.

## Reading

The client receives the following transcript text:
 
```text
It's {pretty cool}. It's {pretty cool how you did that}.
```

... and an array of CollocationOccurrence objects:

```json
{
    "collocations": {
        "count": 1,
        "records": [
            {
                "id": 123,
                "text": "This is the text",
                "ipa_spelling": "ˈðɪs ˈɪz ðə ˈtɛkst",
                "usage_examples": {
                    "count": 3,
                    "records": [
                        {"text": "This is the text in which will appear.."},
                        {"text": "I will tell you that this is the text."},
                        {"text": "I don't really know if this is the text."}
                    ]
                }
            }
        ]
    }
}
```

The client substitutes the curly braces in the transcript with HTML `<span>` tags.
An attributes on each `<span>` tag is set to the `id` of the CollocationOccurrence object it represents.

```html
It's <span id="8365" class="collocation">pretty cool</span>. 
It's <span id="1092" class="collocation">pretty cool how you did that</span>.
```

Sometimes you want to change what default values are returned by different parts of system.
This pages describes places related to defaults.


## Unknown translation key

When translation not found, each resolver defines how to handle this.<br>
But default translation resolvers provides hooks for it.

### FallbackTranslationResolver and BasicTranslationResolver

You can override `getMissingText` method - it is called when all previous lookups returned nothing

## No translation resolved

When translation resolver returns `null` value, `Renderer#onNullTranslation` method is called inside `I18nEngine#parse`

## No parsed template found in StringRenderer and ComponentRenderer

When template string is failed to be parsed, `TemplateCache#getOrCompute` returns `null`.<br>
In this case, these renderers invoke `onParsingFailed` method which can be overriden.<br>
By default it returns translation key stored in current context.

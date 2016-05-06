# Disco Pane Brainstorming

## Static approach

With the static approach, when we want to change the list of add-ons or editorial content:
  1. The change needs to be checked in
  2. Translated strings need to be extracted to appear in pontoon
  3. The strings need to be translated (and those translations are automatically committed to our repos)

If a push happens after step 1 or 2 before step 3 is done for all languages, users will see untranslated content.

## Dynamic approach

With the dynamic approach, when we want to change the list of add-ons or editorial content:
  1. The translated strings need to be communicated to translators manually
  2. Translations need to be gathered by Scott in all languages
  3. Once all translations are ready, Scott can use the admin tool to make the changes in one go

Content is always coherent, and not dependent on push schedule (so typos can be fixed easily for instance) but gathering translations needs to happen manually.

We would store the translations like we store the add-ons translations, expose them for read/write through the API field we already have. An admin tool would need to be written.

***

In any case, we *will* need some dynamic layer, we can't make everything static, since we need to
check that the add-ons still exist, we need their latest public version, we need to pull them out quickly in case of security problems, etc

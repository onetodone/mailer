# @onetodone/mailer

## 1.0.0

### Major Changes

- d9691a0: First stable release: from this version on, breaking changes come only in major versions.
  
  - The API is the same as in 0.3.8. Upgrading from 0.3.x needs no code changes.
  - npm's `^0.3.x` range does not include 1.0.0, so update the range yourself: `npm install @onetodone/mailer@^1.0.0`.
  - Features come in minor releases and fixes in patch releases. [Versioning and support](https://github.com/onetodone/mailer/blob/main/docs/versioning.md) lists what counts as a breaking change and which Node.js, TypeScript, nodemailer and NestJS versions are supported.

## 0.3.8

### Patch Changes

- 0bcc557: Add a Mailgun transport that sends through the Mailgun API with no extra dependencies.
  
  - `mailgunTransport({ apiKey, domain, region?, baseUrl?, fetch? })` from `@onetodone/mailer/mailgun`, with the `MailgunTransportOptions` type. It uses the global `fetch` and runs on Node.js, Bun, Deno and edge runtimes.
  - `region` is `us` (default) or `eu`; `baseUrl` overrides it.
  - Attachments with a `cid` go out as inline images. The result's `messageId` is the Message-ID Mailgun assigned.
  - Failures reject with `TRANSPORT_FAILED`, with `status` set to the HTTP status and `cause` to Mailgun's error response. `retryable` is `true` for 429, 5xx and network failures, and `false` for other 4xx answers.
- 0bcc557: Add a Postmark transport that sends through the Postmark API with no extra dependencies.
  
  - `postmarkTransport({ serverToken, messageStream?, baseUrl?, fetch? })` from `@onetodone/mailer/postmark`, with the `PostmarkTransportOptions` type. It uses the global `fetch` and runs on Node.js, Bun, Deno and edge runtimes.
  - `messageStream` defaults to `outbound`, the default transactional stream.
  - Attachments with a `cid` go out as inline images. The result's `messageId` is the Postmark message ID.
  - Failures reject with `TRANSPORT_FAILED`, with `status` set to the HTTP status and `cause` to Postmark's error response (`ErrorCode` and `Message`). `retryable` is `true` for 429, 5xx and network failures, and `false` for other 4xx answers.

## 0.3.7

### Patch Changes

- be6c899: Add built-in texts in Arabic.
  
  - `Locale` gains `ar`. The `locale` setting and the `locale` option of `send` and `render` accept it without `messages`.
  - Emails in Arabic render right to left.
  - If you already send in Arabic through `messages`, your overrides still win, and the keys you leave out come from the built-in texts instead of English.
- be6c899: Add built-in texts in Greek.
  
  - `Locale` gains `el`. The `locale` setting and the `locale` option of `send` and `render` accept it without `messages`.
  - If you already send in Greek through `messages`, your overrides still win, and the keys you leave out come from the built-in texts instead of English.
- be6c899: Add built-in texts in Hebrew.
  
  - `Locale` gains `he`. The `locale` setting and the `locale` option of `send` and `render` accept it without `messages`.
  - Emails in Hebrew render right to left.
  - If you already send in Hebrew through `messages`, your overrides still win, and the keys you leave out come from the built-in texts instead of English.
- be6c899: Add built-in texts in Hindi.
  
  - `Locale` gains `hi`. The `locale` setting and the `locale` option of `send` and `render` accept it without `messages`.
  - If you already send in Hindi through `messages`, your overrides still win, and the keys you leave out come from the built-in texts instead of English.
- be6c899: Add built-in texts in Hungarian.
  
  - `Locale` gains `hu`. The `locale` setting and the `locale` option of `send` and `render` accept it without `messages`.
  - If you already send in Hungarian through `messages`, your overrides still win, and the keys you leave out come from the built-in texts instead of English.
- be6c899: Add built-in texts in Indonesian.
  
  - `Locale` gains `id`. The `locale` setting and the `locale` option of `send` and `render` accept it without `messages`.
  - If you already send in Indonesian through `messages`, your overrides still win, and the keys you leave out come from the built-in texts instead of English.
- be6c899: Add built-in texts in Slovak.
  
  - `Locale` gains `sk`. The `locale` setting and the `locale` option of `send` and `render` accept it without `messages`.
  - If you already send in Slovak through `messages`, your overrides still win, and the keys you leave out come from the built-in texts instead of English.
- be6c899: Add built-in texts in Vietnamese.
  
  - `Locale` gains `vi`. The `locale` setting and the `locale` option of `send` and `render` accept it without `messages`.
  - If you already send in Vietnamese through `messages`, your overrides still win, and the keys you leave out come from the built-in texts instead of English.

## 0.3.6

### Patch Changes

- e199f0c: Load built-in languages on demand, which keeps them out of the main entry.
  
  - English is part of the main entry. Every other built-in language is a separate file that loads the first time `send` or `render` uses it, and stays cached in the mailer.
  - `locale: '<code>'` keeps working with no setup, and the `Locale` type is unchanged.
  - Bundlers that split code (webpack, Vite, Next.js, esbuild with `splitting`) keep the languages out of the main bundle; bundlers without code splitting still include all of them.

## 0.3.5

### Patch Changes

- bfd8502: Add built-in texts in Russian.
  
  - `Locale` gains `ru`. The `locale` setting and the `locale` option of `send` and `render` accept it without `messages`.
  - If you already send in Russian through `messages`, your overrides still win, and the keys you leave out come from the built-in texts instead of English.

## 0.3.4

### Patch Changes

- 1ac4e0f: Add built-in texts in Bulgarian.
  
  - `Locale` gains `bg`. The `locale` setting and the `locale` option of `send` and `render` accept it without `messages`.
  - If you already send in Bulgarian through `messages`, your overrides still win, and the keys you leave out come from the built-in texts instead of English.
- 1ac4e0f: Add built-in texts in Danish.
  
  - `Locale` gains `da`. The `locale` setting and the `locale` option of `send` and `render` accept it without `messages`.
  - If you already send in Danish through `messages`, your overrides still win, and the keys you leave out come from the built-in texts instead of English.
- 1ac4e0f: Add built-in texts in Spanish.
  
  - `Locale` gains `es`. The `locale` setting and the `locale` option of `send` and `render` accept it without `messages`.
  - If you already send in Spanish through `messages`, your overrides still win, and the keys you leave out come from the built-in texts instead of English.
- 1ac4e0f: Add built-in texts in Finnish.
  
  - `Locale` gains `fi`. The `locale` setting and the `locale` option of `send` and `render` accept it without `messages`.
  - If you already send in Finnish through `messages`, your overrides still win, and the keys you leave out come from the built-in texts instead of English.
- 1ac4e0f: Add built-in texts in Croatian.
  
  - `Locale` gains `hr`. The `locale` setting and the `locale` option of `send` and `render` accept it without `messages`.
  - If you already send in Croatian through `messages`, your overrides still win, and the keys you leave out come from the built-in texts instead of English.
- 1ac4e0f: Add built-in texts in Kazakh.
  
  - `Locale` gains `kk`. The `locale` setting and the `locale` option of `send` and `render` accept it without `messages`.
  - If you already send in Kazakh through `messages`, your overrides still win, and the keys you leave out come from the built-in texts instead of English.
- 1ac4e0f: Add built-in texts in Korean.
  
  - `Locale` gains `ko`. The `locale` setting and the `locale` option of `send` and `render` accept it without `messages`.
  - If you already send in Korean through `messages`, your overrides still win, and the keys you leave out come from the built-in texts instead of English.
- 1ac4e0f: Add built-in texts in Norwegian (Bokmål).
  
  - `Locale` gains `nb`. The `locale` setting and the `locale` option of `send` and `render` accept it without `messages`.
  - If you already send in Norwegian (Bokmål) through `messages`, your overrides still win, and the keys you leave out come from the built-in texts instead of English.
- 1ac4e0f: Add built-in texts in Dutch.
  
  - `Locale` gains `nl`. The `locale` setting and the `locale` option of `send` and `render` accept it without `messages`.
  - If you already send in Dutch through `messages`, your overrides still win, and the keys you leave out come from the built-in texts instead of English.
- 1ac4e0f: Add built-in texts in Portuguese.
  
  - `Locale` gains `pt`. The `locale` setting and the `locale` option of `send` and `render` accept it without `messages`.
  - The texts are in Brazilian Portuguese and address the reader as «você».
  - If you already send in Portuguese through `messages` under `pt`, your overrides still win, and the keys you leave out come from the built-in texts instead of English. A tag such as `pt-BR` or `pt-PT` in `messages` stays a separate locale and does not use the `pt` texts.
- 1ac4e0f: Add built-in texts in Slovenian.
  
  - `Locale` gains `sl`. The `locale` setting and the `locale` option of `send` and `render` accept it without `messages`.
  - If you already send in Slovenian through `messages`, your overrides still win, and the keys you leave out come from the built-in texts instead of English.
- 1ac4e0f: Add built-in texts in Serbian.
  
  - `Locale` gains `sr`. The `locale` setting and the `locale` option of `send` and `render` accept it without `messages`.
  - The texts are in Cyrillic script. A tag such as `sr-Latn` in `messages` stays a separate locale and does not use the `sr` texts.
  - If you already send in Serbian through `messages` under `sr`, your overrides still win, and the keys you leave out come from the built-in texts instead of English.
- 1ac4e0f: Add built-in texts in Swedish.
  
  - `Locale` gains `sv`. The `locale` setting and the `locale` option of `send` and `render` accept it without `messages`.
  - If you already send in Swedish through `messages`, your overrides still win, and the keys you leave out come from the built-in texts instead of English.
- 1ac4e0f: Add built-in texts in Turkish.
  
  - `Locale` gains `tr`. The `locale` setting and the `locale` option of `send` and `render` accept it without `messages`.
  - If you already send in Turkish through `messages`, your overrides still win, and the keys you leave out come from the built-in texts instead of English.

## 0.3.3

### Patch Changes

- ce62da9: Add built-in templates for data exports, inactive accounts and policy updates: `dataExportReady`, `inactiveAccountWarning` and `policyUpdated`.
  
  - `dataExportReady` sends the download link for a copy of the user's data, such as for a GDPR request. Props: `downloadUrl` (required), `userName`, `expiresInMinutes`, `supportUrl`.
  - `inactiveAccountWarning` warns that an inactive account will be deleted unless the owner signs in. Props: `deletionDate` (required), `userName`, `lastSignInAt`, `timeZone`, `signInUrl` (default `branding.appUrl`).
  - `policyUpdated` announces changes to the terms of service (`policy: 'terms'`) or the privacy policy (`policy: 'privacy'`). Props: `policy` and `policyUrl` (required), `userName`, `effectiveAt`, `timeZone`, `changes` (a list of short summaries in the recipient's language).
  - Texts in every built-in locale; prop types `DataExportReadyProps`, `InactiveAccountWarningProps`, `PolicyUpdatedProps`.
- ce62da9: Add built-in security notices for passkeys, recovery codes, API keys and unlocked accounts: `passkeyAdded`, `passkeyRemoved`, `recoveryCodeUsed`, `apiKeyCreated`, `apiKeyExpiring` and `accountUnlocked`.
  
  - `passkeyAdded` and `passkeyRemoved` take the same optional props: `userName`, `passkeyName`, `changedAt`, `timeZone`, `ip`, `device`, `secureUrl`, `supportUrl`.
  - `recoveryCodeUsed` reports a sign-in with a two-factor recovery code. `remainingCodes` shows how many are left, and at `0` the email asks for new ones; `regenerateUrl` adds a button for that. Other optional props: `userName`, `usedAt`, `timeZone`, `ip`, `device`, `secureUrl`, `supportUrl`.
  - `apiKeyCreated` reports a new API key or personal access token, with a way to revoke it through `manageUrl`. Optional props: `userName`, `keyName`, `createdAt`, `expiresAt`, `timeZone`, `ip`, `manageUrl`, `supportUrl`. Neither API key template takes the key itself.
  - `apiKeyExpiring` reminds the owner to replace a key before it expires. Props: `expiresAt` (required), `userName`, `keyName`, `timeZone`, `manageUrl`.
  - `accountUnlocked` is the counterpart of `accountLocked`. Optional props: `userName`, `unlockedAt`, `timeZone`, `signInUrl` (default `branding.appUrl`), `supportUrl`.
  - Texts in every built-in locale; prop types `PasskeyAddedProps`, `PasskeyRemovedProps`, `RecoveryCodeUsedProps`, `ApiKeyCreatedProps`, `ApiKeyExpiringProps`, `AccountUnlockedProps`.
- ce62da9: Fix four spellings in the Belarusian Latin (`be-Latn`) texts to match standard Łacinka.
  
  - `parola` instead of `parolia` in `resetPassword`, `twoFactorEnabled` and `twoFactorDisabled`; `liście` instead of `liscie` in `emailChangeRequested`; `Pryłada` instead of `Prylada` in `newSignIn`; `niaŭdałych` instead of `niaŭdalych` in `accountLocked`.
  - If you override these texts through `messages`, your overrides still win.
- ce62da9: Add built-in templates for invitations: `teamInvite`, `userInvite` and `inviteAccepted`.
  
  - `teamInvite` invites someone to an organization, team or workspace in your app. Props: `organizationName` and `acceptUrl` (required), `userName`, `inviterName`, `inviterEmail`, `role`, `expiresInMinutes`.
  - `userInvite` invites someone to an account created for them, such as by an admin, where they set a password through `acceptUrl` (required). Other props: `userName`, `inviterName`, `inviterEmail`, `expiresInMinutes`.
  - `inviteAccepted` tells the person who sent an invitation that it was accepted. Props: `memberName` (required), `userName`, `organizationName`, `membersUrl`.
  - Texts in every built-in locale; prop types `TeamInviteProps`, `UserInviteProps`, `InviteAcceptedProps`.
- ce62da9: Add built-in templates for organization members: `memberRoleChanged`, `memberRemoved`, `ownershipReceived` and `ownershipTransferred`.
  
  - `memberRoleChanged` tells a member about their new role. Props: `organizationName` and `role` (required), `userName`, `previousRole`, `changedByName`, `organizationUrl`.
  - `memberRemoved` tells a member they were removed and that their own account stays active. Props: `organizationName` (required), `userName`, `removedByName`.
  - `ownershipReceived` goes to the new owner of an organization. Props: `organizationName` (required), `userName`, `previousOwnerName`, `organizationUrl`.
  - `ownershipTransferred` goes to the former owner, with what to do if they did not make the transfer. Props: `organizationName` (required), `userName`, `newOwnerName`, `newRole`, `transferredAt`, `timeZone`, `ip`, `supportUrl`.
  - Texts in every built-in locale; prop types `MemberRoleChangedProps`, `MemberRemovedProps`, `OwnershipReceivedProps`, `OwnershipTransferredProps`.

## 0.3.2

### Patch Changes

- 622ffc1: Add a NestJS module: `@onetodone/mailer/nestjs` provides the mailer as an injectable service.
  
  - `MailerModule.forRoot(options)` takes every `createMailer` setting; `MailerModule.forRootAsync({ imports, inject, useFactory })` builds them from other providers, such as `ConfigService`. Invalid settings fail at startup with `INVALID_CONFIG`.
  - The module is global by default; `isGlobal: false` makes it a regular module.
  - `MailerService` has `send`, `render` and `close`, is injected by class, and closes the transport when the application shuts down. `MailerService<typeof templates, 'sk'>` types `send` and `render` for custom templates and added locales.
  - Types: `MailerModuleOptions`, `MailerModuleAsyncOptions`.
  - `@nestjs/common` 10 or later is an optional peer dependency, needed only for `@onetodone/mailer/nestjs`.
- 622ffc1: Require zod 4.6.7 or later.
  
  - The `zod` dependency range is `^4.6.7`, so installs pick up the latest zod 4.6 fixes. Your own templates can keep any Standard Schema library.

## 0.3.1

### Patch Changes

- 7e5a398: Run the main entry and the Resend transport on Bun, Deno and edge runtimes such as Cloudflare Workers.
  
  - The main entry and `@onetodone/mailer/resend` import no Node.js built-in modules, so they load without Node.js compatibility flags. `@onetodone/mailer/smtp` still needs Node.js.
  - A failing `onSent` or `onError` hook is reported with `process.emitWarning` as a `MailerWarning` where `process.emitWarning` exists, and with `console.warn` elsewhere.

## 0.3.0

### Minor Changes

- 5b43735: Give layouts the text direction of the email as `LayoutContext.dir`.
  
  - `dir` is `'rtl'` for languages written right to left, such as Arabic and Hebrew, and `'ltr'` otherwise. Set it as the `dir` attribute of your layout's markup.
  - `dir` is required, so code that builds a `LayoutContext` by hand, such as a unit test of a custom layout, needs it too. Layouts passed to `createMailer` need no change.
  - Migration: add `dir` where you build a `LayoutContext` yourself, for example `defaultLayout({ ...context, dir: 'ltr' })` or `{ branding, theme, locale: 'en', dir: 'ltr', subject, preheader, content, messages }`.
- f9a5407: Remove the `UiMessages` type from the public exports.
  
  - No exported function or type uses it, so it described nothing users can pass or receive.
  - Migration: if you import `UiMessages`, replace it with `{ readonly linkFallback: string }`.
- f9a5407: Rename the `ctaUrl` prop of the `welcome` template to `startUrl`.
  
  - `WelcomeProps` has `startUrl` instead of `ctaUrl`: an absolute `http:` or `https:` link behind the "Get started" button, `branding.appUrl` by default. The name follows the other link props, which are named after their action (`verifyUrl`, `resetUrl`, `signInUrl`).
  - `send` and `render` reject `ctaUrl` with `INVALID_PROPS`.
  - Migration: replace `props: { ctaUrl }` with `props: { startUrl }` in `mailer.send('welcome', …)` and `mailer.render('welcome', …)`.

### Patch Changes

- f9a5407: Remove the unused `zod` import from the type declarations.
  
  - Type checking a project that uses the package does not load zod's declarations through it. zod stays a runtime dependency.
  - No exported type changes.
- f9a5407: Document the semver policy of the `MailerErrorCode` type: codes can be added in a minor release.
  
  - A `switch` over `error.code` needs a `default` branch. Existing codes keep their meaning.
- f9a5407: Make `instanceof MailerError` work across the ESM and CommonJS builds.
  
  - When an app loads both builds, for example an ESM app with a CommonJS dependency that also uses the package, `error instanceof MailerError` holds for errors from either build.
  - `instanceof` against your own subclass of `MailerError` matches only instances of that subclass.
- 33827e1: Add a Resend transport: `resendTransport` from `@onetodone/mailer/resend`.
  
  - `resendTransport({ apiKey, baseUrl?, fetch? })` sends through the Resend API with the built-in `fetch` and needs no extra package.
  - Every field of the email is sent, including cc, bcc, reply-to, headers and attachments. Attachments with a `cid` go out as inline images.
  - `send` resolves with the Resend email ID as `messageId`.
  - A failed delivery rejects with `TRANSPORT_FAILED`, with the HTTP status in `status` and Resend's error response in `cause`. `retryable` is `true` for a rate limit or quota, a conflict, a server error or a network failure, and `false` for any other 4xx.
  - Invalid settings throw `INVALID_CONFIG`; the API key never appears in the message.
- 33827e1: Tell retryable delivery failures from rejected emails through `MailerError.retryable` and `MailerError.status`.
  
  - `retryable` is `true` when the same email may be delivered on a later attempt, `false` when another attempt fails the same way, and `undefined` when unknown.
  - `status` holds the SMTP reply code or the HTTP status of the provider's API when the provider answered.
  - `smtpTransport` sets them on `TRANSPORT_FAILED`: a 4xx reply, a lost connection or a timeout is retryable, a 5xx reply is not.
  - Your own transport can set them by throwing `new MailerError('TRANSPORT_FAILED', message, { cause, retryable, status })`; the `MailerErrorOptions` type describes the options.
  - The meaning of `TRANSPORT_FAILED` is unchanged, and errors your transport throws without these fields keep them `undefined`.
- 5b43735: Render emails in right-to-left languages, such as Arabic and Hebrew, right to left.
  
  - The direction follows the email's locale. For a right-to-left locale the built-in layout sets `dir="rtl"` and aligns the content to the right, and Outlook on Windows aligns buttons, codes and images to the right too.
  - Codes from `ui.code` and the link from `ui.linkFallback` stay left to right inside right-to-left text, so `123 456` keeps its order.
  - Templates receive the direction as `dir` (`'ltr'` or `'rtl'`) next to `locale`, for markup of their own.
  - Emails in left-to-right languages render exactly as before.

## 0.2.6

### Patch Changes

- 5d9000a: Add built-in texts in Chinese (Simplified).
  
  - `Locale` gains `zh`. The `locale` setting and the `locale` option of `send` and `render` accept it without `messages`.
  - If you already send in Chinese (Simplified) through `messages`, your overrides still win, and the keys you leave out come from the built-in texts instead of English.
  - Thanks [@SuparvaCode](https://github.com/SuparvaCode) for the translation!

## 0.2.5

### Patch Changes

- 05143f7: Document integrations and show every email in the README and docs.
  
  - Screenshots of every built-in email, and a [live preview](https://onetodone.github.io/mailer/) of every email in every built-in language.
  - Recipes for Better Auth, Auth.js, Express, Fastify, Next.js, NestJS and BullMQ.
  - No changes to the API or to the rendered emails.

## 0.2.4

### Patch Changes

- b762136: Add plural forms to the texts of custom templates.
  
  - A text in a template's `messages` may be plural forms instead of a string: one text per `Intl.PluralRules` category (`zero`, `one`, `two`, `few`, `many`, `other`), such as `items: { one: '{count} item', other: '{count} items' }`. `other` is required in `en`.
  - `t('<name>.<key>', { count })` and `t.html` pick the form for `count` through the plural rules of the email's locale; `{count}` is the number formatted for the locale. A category without a form uses `other`. `count` is required at compile time for texts with plural forms.
  - Other locales of the template and the mailer's `messages` give plural forms for those keys category by category and may add categories the English texts leave out, such as `few` and `many`. Categories a locale leaves out fall back to English.
  - `createMailer` throws `INVALID_CONFIG` for plural forms without `other` in `en`, an unknown plural category, and a locale text whose form differs from `en` (a string where `en` has plural forms, or the other way round).
  - `TemplateTexts` and `TemplateMessages` accept plural forms. `Translate` and `TemplateRenderContext` take an optional second type parameter with the keys of texts with plural forms.

## 0.2.3

### Patch Changes

- f993009: Add built-in text in Belarusian (Latin).
  
  - `Locale` gains `be-Latn`. The `locale` setting and the `locale` option of `send` and `render` accept it without `messages`.
  - If you already send in Belarusian (Latin) through `messages`, your overrides still win, and the keys you leave out come from the built-in text instead of English.

## 0.2.2

### Patch Changes

- 51208d0: Add built-in texts in Czech, Estonian, French, Georgian, German, Italian, Japanese, Latvian, Lithuanian, Polish, Romanian, Thai and Ukrainian.
  
  - `Locale` gains `cs`, `de`, `et`, `fr`, `it`, `ja`, `ka`, `lt`, `lv`, `pl`, `ro`, `th` and `uk`. The `locale` setting and the `locale` option of `send` and `render` accept them without `messages`.
  - The texts address the reader politely (`Sie`, `vous`, `vy`, `ви` and so on), except Polish and Italian, which use the informal form common in apps there. Reword any text through `messages`.
  - If you already send in one of these languages through `messages`, your overrides still win, and the keys you leave out come from the built-in texts instead of English.

## 0.2.1

### Patch Changes

- 817dab4: Document the semver policy of the `Locale` type: built-in locales can be added in any release.
  
  - `Locale` lists the built-in locales and gains values whenever a built-in locale is added, in any release, so code that requires every `Locale` value (such as `Record<Locale, …>`) is not covered by semver.
  - If you already use a locale through `messages` and it becomes built-in, your overrides still win; keys you did not override come from the built-in texts instead of English.
- 1f1d989: Add per-locale texts to custom templates.
  
  - `defineTemplate` accepts `messages`: the template's texts by locale. `en` is required and lists every text key; other locales may leave keys out, which fall back to English key by key. Plural forms are not supported in template texts.
  - In a template with `messages`, `t` and `t.html` take the template's own keys under its name, such as `t('invoice.subject', { number })`, plus the `common` keys, and reject any other key at compile time. A template without `messages` keeps `t` for every built-in key.
  - The `messages` setting of `createMailer` overrides the texts of registered custom templates under their names, with the same English fallback as the built-in texts. `MessagesOverrides<typeof templates>` and `LocaleMessages<typeof templates>` type such overrides outside the `createMailer` call.
  - A custom template with `messages` that replaces a built-in template also replaces the built-in texts of that template in every locale.
  - `createMailer` throws `INVALID_CONFIG` for template texts that are not strings, a missing `en`, a key that `en` does not have, a locale that is neither built-in nor a key of `messages`, and a template with `messages` named `common` or containing a dot.
  - Types `TemplateMessages` and `TemplateTexts`. `Template`, `TemplateRenderContext`, `Translate`, `MessagesOverrides` and `LocaleMessages` take optional type parameters, and `TemplateProps` accepts templates with `messages`.

## 0.2.0

### Minor Changes

- 7bc8714: Add built-in emails that confirm an account deletion and tell the owner once the account is deleted.
  
  - `confirmAccountDeletion` asks the owner to confirm the deletion with a button to `confirmUrl`, and warns that a deleted account and its data can't be restored. Props: `confirmUrl`, `userName`, `expiresInMinutes` (`ConfirmAccountDeletionProps`).
  - `accountDeleted` tells the owner that the account was deleted, with a way to contact support if it wasn't them (`supportUrl`, else `branding.supportEmail`). Every prop is optional: `userName`, `supportUrl` (`AccountDeletedProps`).
  - Texts in English and Belarusian, overridable through `messages` in the `confirmAccountDeletion` and `accountDeleted` sections. Apps that keep deleted accounts for a grace period can reword `confirmAccountDeletion.warning` and `accountDeleted.farewell`.
- 45611f1: Add built-in templates for changing the email address.
  
  - `verifyEmailChange` goes to the new address and asks the user to confirm it. Props: `verifyUrl`, `userName`, `expiresInMinutes` (`VerifyEmailChangeProps`).
  - `emailChangeRequested` goes to the current address when a change is requested. It names `newEmail` and offers a button that cancels the change (`cancelUrl`), or a way to contact support without it (`supportUrl`, else `branding.supportEmail`). Props: `newEmail`, `userName`, `requestedAt`, `timeZone`, `ip`, `cancelUrl`, `supportUrl` (`EmailChangeRequestedProps`).
  - `emailChanged` goes to the old address once the change is done, with a way to contact support. Every prop is optional: `userName`, `newEmail`, `changedAt`, `timeZone`, `ip`, `supportUrl` (`EmailChangedProps`).
  - `newEmail` accepts any non-empty text, so a masked address such as `l***@example.com` works.
  - Texts in English and Belarusian, overridable through `messages` in the `verifyEmailChange`, `emailChangeRequested` and `emailChanged` sections.
  - `Messages` describes the full built-in dictionary and gains keys whenever built-in templates are added, in any release, so a full dictionary typed as `Messages` is not covered by semver. Use `MessagesOverrides` (or `LocaleMessages` for one locale) for your own texts; keys you leave out fall back to English.
  - Polish the Belarusian wording of the `resetPassword` intro: «Націсніце кнопку, каб задаць новы пароль.»
  - Migration: if you type a full dictionary as `Messages`, add the `verifyEmailChange`, `emailChangeRequested` and `emailChanged` sections, or check it with `satisfies MessagesOverrides` instead, so that missing keys fall back to English.
- ffa8d14: Add built-in security notices for new sign-ins, two-factor authentication changes and locked accounts.
  
  - `newSignIn` tells the owner about a sign-in, such as from a new device, and lists `signedInAt`, `device`, `location` and `ip` when you pass them. It offers a button to a page that secures the account (`secureUrl`), or a way to contact support without it (`supportUrl`, else `branding.supportEmail`). Every prop is optional: `userName`, `signedInAt`, `timeZone`, `ip`, `device`, `location`, `secureUrl`, `supportUrl` (`NewSignInProps`).
  - `twoFactorEnabled` and `twoFactorDisabled` tell the owner that two-factor authentication was turned on or off, with a way to contact support. Every prop is optional: `userName`, `changedAt`, `timeZone`, `ip`, `supportUrl` (`TwoFactorEnabledProps`, `TwoFactorDisabledProps`).
  - `accountLocked` tells the owner that the account was locked after too many failed sign-in attempts, shows `lockedUntil` and `ip` when you pass them, and offers a button that unlocks the account (`unlockUrl`), or help from support without it (`supportUrl`, else `branding.supportEmail`). It ends with advice to choose a new password for owners who did not try to sign in. Every prop is optional: `userName`, `lockedUntil`, `timeZone`, `ip`, `unlockUrl`, `supportUrl` (`AccountLockedProps`).
  - Texts in English and Belarusian, overridable through `messages` in the `newSignIn`, `twoFactorEnabled`, `twoFactorDisabled` and `accountLocked` sections.
- a32a33f: Add built-in templates for one-time codes, sign-in links and welcome emails.
  
  - `otpCode` sends a one-time code for sign-in, two-step verification or confirming an action. Props: `code`, `userName`, `expiresInMinutes` (`OtpCodeProps`). The subject and inbox preview leave out the code, because they show in notifications and on lock screens; both texts accept `{code}`, so a `messages` override can add it.
  - `magicLink` sends a link that signs the user in without a password and tells the reader not to share it. Props: `signInUrl`, `userName`, `expiresInMinutes` (`MagicLinkProps`).
  - `welcome` greets a new user with a button to `ctaUrl`, or to `branding.appUrl` without it. Every prop is optional: `userName`, `ctaUrl` (`WelcomeProps`).
  - Texts in English and Belarusian, overridable through `messages` in the `otpCode`, `magicLink` and `welcome` sections.

### Patch Changes

- 99f9462: Add attachments and inline images.
  
  - `mailer.send` accepts `attachments`: files with a `filename`, `content` (a `Buffer`, a `Uint8Array`, or text sent as UTF-8), an optional `contentType` and an optional `cid`. Without `contentType`, the type is guessed from the file name extension, with `application/octet-stream` as the fallback, and text content gets `; charset=utf-8`.
  - An attachment with a `cid` is an inline image that the HTML shows through `cid:<cid>`. After rendering, `send` checks the HTML, layout included, and rejects with `INVALID_OPTIONS` naming every `cid:` reference without an attachment, before anything is sent. An attachment whose `cid` the HTML never references is sent as a regular attachment.
  - `ui.image(src, { alt, width, height })` shows an image from an absolute `http:` or `https:` URL, or an attachment through a `cid:` reference. It renders email-safe markup with an explicit width (534 px, the content width, by default and at most), shrinks on narrow screens, and shows the alt text in the plain-text version. An invalid source throws `UNSAFE_URL`.
  - File names and content types with line breaks or other control characters are rejected with `INVALID_OPTIONS`, so attachments cannot inject MIME headers through any transport. Content types must be MIME types, and a `cid` uses ASCII letters, digits, `.`, `_`, `-` and `@` and is unique within an email.
  - `smtpTransport` delivers attachments, with inline images next to the HTML. `consoleTransport` prints the name, type and size of each attachment, and `memoryTransport` records them in `sent`.
  - `OutgoingMessage` has an optional `attachments` list, in which `contentType` is always set and `cid` is set only on referenced inline images. A custom transport must deliver every attachment or reject.
  - Hook events list the `filename`, `contentType` and `size` of each attachment, never its content.
  - Types `Attachment`, `OutgoingAttachment`, `AttachmentInfo` and `ImageOptions`.

## 0.1.1

### Patch Changes

- d50257b: Remove source maps from the published package, which halves its unpacked size. The JavaScript and type declarations are unchanged apart from their `sourceMappingURL` comments. The JavaScript is not minified, so stack traces that point into `dist` stay readable.

## 0.1.0

### Minor Changes

- 894134a: First public release: typed transactional emails for Node.js. It ships built-in templates for email verification, password reset and password change notices, branding from configuration, English and Belarusian texts with overrides and extra locales, custom layouts and templates, and SMTP, memory and console transports. The README covers setup and every customization level.

### Patch Changes

- 4a50654: Add `createMailer`, the entry point for sending emails.
  
  - `createMailer(config)` validates every setting when it is called, so a wrong setting fails at startup with `INVALID_CONFIG` instead of on the first send. Settings: `transport`, `from`, and optionally `replyTo`, `locale`, `timeZone`, `branding`, `messages`, `layout`, `templates`, `onSent` and `onError`.
  - `mailer.send(name, { to, cc, bcc, replyTo, headers, locale, props })` renders a template and hands it to the transport. It resolves with the transport's result. `props` can be left out when every prop of the template is optional, as for `passwordChanged`.
  - `mailer.render(name, { locale, props })` returns `{ subject, html, text }` without sending, for previews and tests.
  - `mailer.close()` closes the transport, such as an SMTP connection pool.
  - Templates from `defineTemplate` passed in `templates` are added to the built-in ones or replace a built-in one with the same name. `send` and `render` accept only registered names and check each template's props at compile time. A template's `name` must match its key.
  - `messages` overrides texts key by key and can add locales without built-in texts, such as `pl`, which fall back to English. The `locale` setting and the per-call `locale` accept the built-in locales and the keys of `messages`. Unknown text keys and invalid locale tags fail validation.
  - Addresses can be `user@example.com`, `Name <user@example.com>` or `{ name, address }`, one or a list, and reach the transport exactly as passed. Line breaks in addresses, display names and header values are rejected, and header names must be printable ASCII without spaces or colons, which blocks header injection with any transport.
  - `MailerError` code `INVALID_OPTIONS` for invalid `send` and `render` options. Errors from custom transports are wrapped in `TRANSPORT_FAILED` with the error as `cause`; a `MailerError` from the transport passes through.
  - `onSent` and `onError` hooks receive the template name, locale, addresses, subject, headers and duration, plus the transport result or the error. Events never contain the email body or the props, so they are safe to log. `send` waits for the hooks, but a failing hook never changes its outcome; the failure is reported with `process.emitWarning` as a `MailerWarning`.
  - Types `Mailer`, `MailerConfig`, `SendOptions`, `RenderOptions`, `RenderedEmail`, `MailEvent`, `MailSentEvent`, `MailErrorEvent`, `MessagesOverrides`, `LocaleMessages`, and the props of the built-in templates: `VerifyEmailProps`, `ResetPasswordProps` and `PasswordChangedProps`.
  - `Branding` and `ThemeInput` show field documentation in editors.
- b1c2ccd: Add the email rendering core.
  
  - `html` tagged template that escapes every interpolated value, `raw()` for trusted markup, and `safeUrl()`, which accepts only absolute `http:` and `https:` links.
  - `MailerError` with a machine-readable `code` (`INVALID_CONFIG`, `UNSAFE_URL`).
  - `defaultLayout`: a 600px table-based layout with inline styles, a hidden preheader, a `color-scheme` meta tag, the logo or company name in the header, and a footer with footer text, a support link and a copyright line. Every email also gets a plain-text version.
  - `defineLayout` for custom layouts, with types for the layout context, branding and theme tokens.
  - Content blocks (`heading`, `paragraph`, `button`, `linkFallback`, `code`, `note`, `divider`, `spacer`, `raw`) that render to HTML and plain text. The button renders in Outlook through a VML fallback.
  - Branding and theme validation: HEX colors, http(s) URLs and email addresses are checked, and every theme token has a default.
- 15d55e2: Add email templates and translations.
  
  - `defineTemplate` declares a template from a name, a props schema and a render function. Props are validated with any Standard Schema library (zod 4, valibot, arktype): callers pass the schema input, and `render` receives the validated output. The render context provides `props`, `ui` blocks, `t` for texts, `format` for durations and dates, `locale`, `branding` and `theme`.
  - Built-in templates `verifyEmail`, `resetPassword` and `passwordChanged`, with texts in English (default) and Belarusian. `passwordChanged` accepts a `timeZone` prop for the change time (UTC by default).
  - Texts can be overridden key by key; a locale falls back to English for any key it leaves out. `t` fills `{name}` placeholders (with `{companyName}` always available), and `t.html` escapes the text and plain values while inserting markup from the `html` tag as-is. Durations use the plural rules of the locale.
  - `MailerError` codes `INVALID_PROPS` (with the schema issues as `cause`) and `UNKNOWN_TEMPLATE`.
  - Types `Template`, `TemplateContent`, `TemplateProps`, `TemplateRenderContext`, `Translate`, `Formatters`, `Messages`, `MessageKey` and `Locale`.
  - The plain-text version of a `mailto:` link shows the bare address.
- 5347fbc: Add mail transports.
  
  - `MailTransport` interface for delivering rendered emails through any provider, with the `OutgoingMessage`, `SendResult`, `MailAddress` and `MailAddresses` types. Addresses can be strings (`user@example.com`, `My App <no-reply@myapp.loc>`) or `{ name, address }` objects, one or a list, with `cc`, `bcc`, `replyTo` and custom `headers`.
  - `memoryTransport()` records emails in `sent` instead of sending them, with `clear()` to reset between tests.
  - `consoleTransport()` prints the addresses, subject and plain-text version of each email, for local development. Pass `log` to send the output somewhere else.
  - `smtpTransport()` from `@onetodone/mailer/smtp` sends over SMTP with nodemailer (optional peer dependency, `>=6`). It accepts connection settings (host, port, TLS, credentials, pooling, timeouts), which are validated when the transport is created, or an existing `nodemailer.createTransport()` transporter for setups such as DKIM or OAuth2. `close()` releases pooled connections. The main entry does not load nodemailer.
  - `MailerError` code `TRANSPORT_FAILED`: SMTP failures reject with it, and `cause` holds nodemailer's error.

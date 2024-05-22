Responses to the [Self-Review Questionnaire: Security and Privacy](https://w3ctag.github.io/security-questionnaire/)

> 01.  What information does this feature expose,
>      and for what purposes?

This is a passive feature (markup) which only allows an origin to convey text to a user, as would other [HTML Text-level elements](https://html.spec.whatwg.org/multipage/text-level-semantics.html).

No information about or from the user nor their environment is exposed to any party.

> 02.  Do features in your specification expose the minimum amount of information
>      necessary to implement the intended functionality?

They do not expose any information to anyone, other than conveying text from an origin to a user, as would other [HTML Text-level elements](https://html.spec.whatwg.org/multipage/text-level-semantics.html).

> 03.  Do the features in your specification expose personal information,
>      personally-identifiable information (PII), or information derived from
>      either?

No.

> 04.  How do the features in your specification deal with sensitive information?

This is a passive feature (markup) which only allows an origin to convey text to a user, as would other [HTML Text-level elements](https://html.spec.whatwg.org/multipage/text-level-semantics.html). It is not exposed to sensitive information, and therefore do not need to do anything about it.

> 05.  Do the features in your specification introduce state
>      that persists across browsing sessions?

No.

> 06.  Do the features in your specification expose information about the
>      underlying platform to origins?

No.

> 07.  Does this specification allow an origin to send data to the underlying
>      platform?

No.

> 08.  Do features in this specification enable access to device sensors?

No.

> 09.  Do features in this specification enable new script execution/loading
>      mechanisms?

No.

> 10.  Do features in this specification allow an origin to access other devices?

No.

> 11.  Do features in this specification allow an origin some measure of control over
>      a user agent's native UI?

No.

> 12.  What temporary identifiers do the features in this specification create or
>      expose to the web?

None.

> 13.  How does this specification distinguish between behavior in first-party and
>      third-party contexts?

No difference is made, and none seems appropriate or necessary.

> 14.  How do the features in this specification work in the context of a browser’s
>      Private Browsing or Incognito mode?

No difference is made, and none seems appropriate or necessary.

> 15.  Does this specification have both "Security Considerations" and "Privacy
>      Considerations" sections?

yes.

> 16.  Do features in your specification enable origins to downgrade default
>      security protections?

No.

> 17.  What happens when a document that uses your feature is kept alive in BFCache
>      (instead of getting destroyed) after navigation, and potentially gets reused
>      on future navigations back to the document?

Nothing special. This is just marked up text.

> 18.  What happens when a document that uses your feature gets disconnected?

Nothing special. This is just marked up text.

> 19.  What should this questionnaire have asked?

Nothing additional seems needed. This is not a security of privacy sensitive feature.
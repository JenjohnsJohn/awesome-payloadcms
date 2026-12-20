# awesome-payloadcms

Payload CMS resources and an evaluation exercise.

**Developer preview · MIT**

## Reference shelf

- [payloadcms.com/docs](https://payloadcms.com/docs)
- [payloadcms/payload](https://github.com/payloadcms/payload)
- [payloadcms.com/docs/access-control/overview](https://payloadcms.com/docs/access-control/overview)
- [payloadcms.com/docs/fields/overview](https://payloadcms.com/docs/fields/overview)

## Practical comparison

Model authors and drafts. Verify one author can update their own draft without exposing another author’s draft.

Compare collection access with field restrictions for private reviewer comments.

Record both implementations, input fixtures, exact versions and observed results in a pull request. The [resource file](resources.json) is searchable with `python3 check.py keyword`. Checks validate local formatting and README coverage. External availability and versions need separate review.

## Check locally

```sh
python3 check.py
```

See [next steps](ROADMAP.md) and [contribution guidance](CONTRIBUTING.md).

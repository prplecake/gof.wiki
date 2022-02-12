You can have any number of accounts and any number of feeds per account. An example configuration can be found [here](https://github.com/prplecake/gof/blob/master/gof.yaml.example)

## Feed Options

### url

The URL of the feed, including protocol

Default: *None*

Example:
```yaml
- url: https://example.com/rss.xml
```

### template

The template to use for this feed

Default *None*

Examples:
```yaml
template: '{{.Title}} {{.URL}}'
```

```yaml
template: |-
      {{.Title}}

      {{.URL}}
```

### summary

Default: `false`

```yaml
summary: true
```
    
### format

Default: `plain`

Options:

* plain
* BBCode (Pleroma only)
* HTML (Pleroma only)
* Markdown (Pleroma only)

```yaml
format: plain
```

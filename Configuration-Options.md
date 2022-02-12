You can have any number of accounts and any number of feeds per account. An example configuration can be found [here](https://github.com/prplecake/gof/blob/master/gof.yaml.example).

# accounts

A sequence of account mappings.

## name

The name for the account

Default: *None*

```yaml
- name: example.com
```

## accesstoken

The access token for the account's instance. You can generate one with the [Fediverse API Token Generator](https://tools.splat.soy/fediverse-access-token).

Default: *None*

```yaml
accesstoken: <your_access_token>
```

## instanceurl

The URL of the account's instance.

```yaml
instanceurl: https://example.com
```

## feeds

A sequence of feed  mappings. 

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

A boolean to decide whether to show a summary of an article or not.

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

# lastupdated

A key set by `gof` with the datetime of when it last ran. Used to prevent duplicates from being posted.
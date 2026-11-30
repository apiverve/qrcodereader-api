# QR Code Reader API - Ruby Gem

QR Code Reader is a QR code scanner API that decodes text and web links from uploaded QR code images. Send a JPG, PNG, or GIF file up to 10 MB to retrieve the raw encoded payload, with paid plans adding corner coordinates.

## Installation

Add this line to your application's Gemfile:

```ruby
gem 'apiverve_qrcodereader'
```

And then execute:

```bash
$ bundle install
```

Or install it yourself as:

```bash
$ gem install apiverve_qrcodereader
```

## Getting Started

Get your API key at [APIVerve](https://apiverve.com)

### Basic Usage

```ruby
require 'apiverve_qrcodereader'

# Initialize the client
client = APIVerve::Qrcodereader::Client.new(api_key: "YOUR_API_KEY")

# Make a request
response = client.execute({ image: "https://raw.githubusercontent.com/zxing/zxing/master/core/src/test/resources/blackbox/qrcode-1/1.png" })

# Print the response
puts response
```

### File Upload

```ruby
# Upload a file
response = client.execute_with_file("/path/to/file.jpg")

# Or use a URL
response = client.execute_with_url("https://example.com/image.jpg")
```

### Error Handling

```ruby
begin
  response = client.execute({ image: "https://raw.githubusercontent.com/zxing/zxing/master/core/src/test/resources/blackbox/qrcode-1/1.png" })
  puts response["data"]
rescue APIVerve::Qrcodereader::ValidationError => e
  puts "Validation error: #{e.errors.join(', ')}"
rescue APIVerve::Qrcodereader::APIError => e
  puts "API error: #{e.message}"
  puts "Status code: #{e.status_code}"
end
```

### Debug Mode

```ruby
# Enable debug logging
client = APIVerve::Qrcodereader::Client.new(
  api_key: "YOUR_API_KEY",
  debug: true
)
```

## Example Response

```json
{
  "status": "ok",
  "error": null,
  "data": {
    "text": "MEBKM:URL:http\\://en.wikipedia.org/wiki/Main_Page;;",
    "location": {
      "topLeft": {
        "x": 177.3193597934474,
        "y": 136.7505501895766
      },
      "topRight": {
        "x": 448.1679366259464,
        "y": 141.51963536741036
      },
      "bottomLeft": {
        "x": 154.23652635814304,
        "y": 397.91435038456353
      },
      "bottomRight": {
        "x": 467.51014796868805,
        "y": 398.5768252349065
      }
    },
    "payloadType": "text",
    "parsed": null,
    "codeCount": 1,
    "codes": [
      {
        "text": "MEBKM:URL:http\\://en.wikipedia.org/wiki/Main_Page;;",
        "location": {
          "topLeft": {
            "x": 177.3193597934474,
            "y": 136.7505501895766
          },
          "topRight": {
            "x": 448.1679366259464,
            "y": 141.51963536741036
          },
          "bottomLeft": {
            "x": 154.23652635814304,
            "y": 397.91435038456353
          },
          "bottomRight": {
            "x": 467.51014796868805,
            "y": 398.5768252349065
          }
        },
        "payloadType": "text",
        "parsed": null
      }
    ]
  }
}
```

## Documentation

For more information, visit the [API Documentation](https://docs.apiverve.com/ref/qrcodereader?utm_source=rubygems&utm_medium=referral&utm_content=readme).

## Support

- Website: [https://apiverve.com/marketplace/qrcodereader?utm_source=ruby&utm_medium=referral&utm_content=readme](https://apiverve.com/marketplace/qrcodereader?utm_source=ruby&utm_medium=referral&utm_content=readme)
- Email: hello@apiverve.com

## License

This gem is available under the [MIT License](LICENSE).

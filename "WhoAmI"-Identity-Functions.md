          ___           ___           ___           ___                       ___
         /\  \         /\  \         /\  \         /\  \                     /\__\
        /::\  \       /::\  \       _\:\  \       /::\  \       ___         /:/ _/_         ___
       /:/\:\__\     /:/\:\  \     /\ \:\  \     /:/\:\__\     /\__\       /:/ /\__\       /|  |
      /:/ /:/  /    /:/ /::\  \   _\:\ \:\  \   /:/ /:/  /    /:/__/      /:/ /:/  /      |:|  |
     /:/_/:/__/___ /:/_/:/\:\__\ /\ \:\ \:\__\ /:/_/:/__/___ /::\  \     /:/_/:/  /       |:|  |
     \:\/:::::/  / \:\/:/  \/__/ \:\ \:\/:/  / \:\/:::::/  / \/\:\  \__  \:\/:/  /      __|:|__|
      \::/~~/~~~~   \::/__/       \:\ \::/  /   \::/~~/~~~~   ~~\:\/\__\  \::/__/      /::::\  \
       \:\~~\        \:\  \        \:\/:/  /     \:\~~\          \::/  /   \:\  \      ~~~~\:\  \
        \:\__\        \:\__\        \::/  /       \:\__\         /:/  /     \:\__\          \:\__\
         \/__/         \/__/         \/__/         \/__/         \/__/       \/__/           \/__/

## Accurate location lookup with Rawrify and Amazon CloudFront

### How does it work?
- Amazon CloudFront actually comes with accurate location headers with a few additional configuration steps. Rawrify interprets these headers on the backend, returning the requested information to the user and handling null data where appropriate.
- From public AWS docs, CloudFront determines this information from your public IP address. Ergo, if you use a VPN or some other proxy tool, this information will **not** reflect your real-world location!
- [Here's the doc from AWS that explains this in more detail](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/using-cloudfront-headers.html)

### What should I know before using it?
- It works based off your public IP. If you use a VPN/proxy/spoofing, it won't reflect your real-world location
- You/your code should be able to handle `null` results. This is especially common if using something like TOR. Depending on your location, you could get a full set of null results such as `{"country": null, "city": null, "country-name": null, "coordinates": null}`

### How do I use it?
- If using a Mac/*nix machine: 
- Return your country code in ISO-3166-1 format: `curl https://www.rawrify.com/location?country`
    - Example output: `US`
- Return your country name in a friendly name (as opposed to ISO format): `curl https://www.rawrify.com/location?country-name`
    - Example output: `United States`
- Return your city: `curl https://www.rawrify.com/location?city`
    - Example output: `New York City`
- Return your GPS coordinates in a latitude,longitude format: `curl https://www.rawrify.com/location?coordinates`
    - Example output: `40.73085921310838,-73.99736942121933`
- Return all of the above data in a JSON object: `curl https://www.rawrify.com/location?full`
    - Example output: `{"country": "US", "city": "New York City", "country-name": "United States", "coordinates": "40.73085921310838,-73.99736942121933"}`
# MX-5 Marketplace Feed

`feed.json` is a JSON feed of Mazda MX-5 Facebook Marketplace listings,
gathered and refreshed every 6 hours by Muse for Craig's MX-5 Marketplace
Watch app.

Categories: MX-5 1.8 VVT cars (VVT-mentioning listings only; £600 budget,
over that = offer target), Mk1 front fog lights, Mk2.5 VVT engine looms,
and general MX-5 posts near Bonnyrigg EH19. It also carries a snapshot of
Craig's own Marketplace listings.

Fetch it raw (CORS-friendly):

    https://raw.githubusercontent.com/Jeryn99/mx5-marketplace-feed/main/feed.json

Note: `image_url` values are signed Facebook CDN links that expire; the
feed refresh replaces them every 6 hours. Apps should fall back to a
placeholder if an image fails to load.

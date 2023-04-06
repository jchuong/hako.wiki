# Motivation

There are a couple of apps for the use of serving images, media and documents in the browser:

* *Booru - community uploaded images with tags, namely SzuruBooru for the open source variant
* NextCloud - Google apps replacement
* ChibiSafe - great looking alternative, for uploading and storing images and media as well

The main issues that I want to solve is to have a:

1. Modern development stack (learning opportunity) with a proper infrastructure setup (eg, CICD, automated testing, automated dependency upgrades, k8s and helm charts, etc).
2. Minimal and extensible feature set (ie, not supporting every format, some niceties for tagging, etc)
3. Self-hosting your own images
4. Ability to tag images
5. Ability to create albums of images

# Requirements

1. Ability to attach directory and serve images (already existing images)
2. Ability to upload images to the app, and store it.
3. Create tags, categories of tags, and tag images
4. View images, filter image by tags, display info about the image

It's possible we will need account control and authentication in the future, for now we will target just anonymous use, since it is for self-hosting in your local network.

It would also be nice to have:
* Suggested tagging
* Importing from public urls (pixiv, twitter, boorus) and generate tags on existing platforms
* Ability to serve from an object-store (Amazon s3, Digital Ocean Spaces, Backblaze b2, etc).

## Proposed Stack

* SQLite or PostgreSQL
* Django Ninja API
* Svelte frontend with picocss
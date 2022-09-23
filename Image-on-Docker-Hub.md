# Images on Docker Hub 🐳 
## Why do we maintain a data library image?

It's a way to make data library's archive function callable from a github hosted runner. The code and devOPs setup is bundled together so we know it will work the way it does on our local development containers.  

## How does it fit in our stack?
The [published docker images](https://registry.hub.docker.com/r/nycplanning/library/tags) are used by our custom [data library action](https://github.com/NYCPlanning/action-library-archive/) in pipelines like [pluto](https://github.com/NYCPlanning/db-pluto/blob/e6eea200c79c70abc79ca251d5ce5fdaefec57ca/.github/workflows/publish.yml#L43) and [developments DB](https://github.com/NYCPlanning/db-developments/blob/7581d7751b90bdd584d0d00846cf68ec8ba83ba6/.github/workflows/publish.yml#L28).
There are two images used by the action, `ubuntu-latest` and `ubuntu-staging`.

## Process for updates
The workflow to update the image is [here](https://github.com/NYCPlanning/db-data-library/blob/main/.github/workflows/update_image.yml). This workflow sends the version of data library on the selected branch to one of the two images (staging and latest/production). 

To implement a change, checkout a feature branch and test the changes on the local dev container. Then upload to the staging image and call it with library action v1.2. If that works open a PR to merge the feature branch back to main, and once that's done send the version of data library from main to the production image (tagged `ubuntu-latest`). It's best practice to test each image with the appropriate action 

## Fetching all packages

The very first action that the application performs is fetching all the comunica packages from the github api. See `middleware/packages.ts` for the full implementation details.

## Fetching all mediator data

After the initial load the application will fetch all the necessary information about the mediators. A loading indicator under the mediators title on the right might be noticeable when first loading the page. The reason for this approach is that some mediator packages that were previously fetched does not contain all the information about all the available mediators (e.g. `MediatorNumber` that also includes `MediatorNumberMax` and `MediatorNumberMin`). See `pages/index.vue` under `async mounted()` for the full implemenation details.

## Fetching actor parameter data

When adding a new actor the application will fetch parameter data after creation of the respective component. This ensures qualitative user experience by masking the loading of the parameters (which may take some time). Also here a loading indicator when toggling the parameters might be noticeable. See `components/ObjectComponent.vue` under `async mounter()` for the full implementation details.
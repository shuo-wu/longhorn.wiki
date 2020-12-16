## Update Rancher v2.5 Chart for Longhorn new release
0. Switch to branch `origin/dev-v2.5-source`
1. Make the new Longhorn Chart for Rancher v2.5 ready in advance, and save it in a separate directory. There are 2 ways to prepare the chart:
    1. Run `make CHART=longhorn prepare` to fetch the current Longhorn Chart. Modify the current chart for the new release. Make sure the updated chart is based on the new version chart.
    2. Update the fields `commit` (the commit of Longhorn chart new release) and `packageVersion` (this field should be reset to `00` for each new Longhorn version release) in `packages/longhorn/package.yaml` first. Then Run `make CHART=longhorn prepare` and solve the conflict.
2. Run `make CHART=longhorn clean` to do cleanup first. Then run `make CHART=longhorn prepare` to fetch the current Longhorn Chart.
3. Override `packages/longhorn/charts` with the new chart in step1. Then update the CRD subchart.
4. Modify the fields `commit` and `packageVersion` (reset the version to `00` for each new Longhorn version release) in `packages/longhorn/package.yaml`, and update the roles in the directory `packages/longhorn/overlay/`.
5. Run `make CHART=longhorn patch` to update the patch file.
6. Run `make CHART=longhorn clean` to remove the chart. In the final PR commit, there should be only 3 components in `packages/longhorn`: file `packages/longhorn/package.yaml`, file `packages/longhorn/longhorn.patch`, and directory `packages/longhorn/overlay/`.


## Test Rancher v2.5 Chart for Longhorn new release
0. Switch to branch `origin/dev-v2.5`. Copy directory `charts/longhorn`, directory `assets/longhorn`, and file `assets/index.yaml`
1. Switch to branch `origin/dev-v2.5-source`. 
2. Remove all directories except for `longhorn` in directory `packages` to avoid unexpected intervenes/failure from other charts.
3. Copy the components in step0 back to the Chart repo.
4. Run `make charts`.
5. Create a commit for these changes in a separate PR and push the PR to Github.
6. Use the PR in Rancher Cluster Explorer.

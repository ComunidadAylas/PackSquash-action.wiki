#### This guide is intended for repository maintainers and not for end users. If you do not plan on contributing to this repository, feel free to ignore it.

### Steps for a new release

These steps are based on the corresponding [GitHub documentation](https://docs.github.com/en/actions/creating-actions/about-actions#using-tags-for-release-management).

1. Push commits to an unprotected branch.
2. When the release is ready, update the existing major version tag, if applicable (in this case, `v1`), by running the following commands on your machine:

```console
$ git tag -f v1 <commit hash>
$ git push --force origin v1
```

3. Get your commits merged on a protected branch (for example, `release/v1`) via a PR.
4. Create a GitHub release with the changelog and the full version, including patch and minor numbers, **on** the protected branch. The relevant fields should look like this:

![Release page fields preview](https://i.imgur.com/ePfX38X.png)

### To test the release before it gets merged

Make your workflow file point to your unprotected branch instead, like this:

```yaml
steps:
    - uses: ComunidadAylas/PackSquash-action@master
```
## Technical Considerations

> [!important]
TL:DR - Do not modify the coArchi2 Git repo or its files manually. If you do you will probably corrupt the model.

- coArchi2 uses Git but this doesn't mean that it uses all of Git's features nor does it mean that you can add things to it. For example, Pull Requests and commit GPG signing are not supported.
- coArchi2 does not used text-based comparison, it uses EMFCompare
- coArchi2 manages diffs internally for the model so that it doesn't get corrupted. Do not attempt to manually resolve it.
- The model is a file named `model.archimate` in the root directory. Do not move or rename it.
- Any images are stored in an `images` sub-directory. Do not move or rename it.
- Don't add additional files into the Git repo as these are not managed by coArchi2

If you do decide to mess with any of the above don't then open a GitHub issue when it breaks.

Also, if you don't agree with any of the above design decisions feel free to fork coArchi2 to create your own version. This stuff is free and open source (I shouldn't have to keep reminding people of this).
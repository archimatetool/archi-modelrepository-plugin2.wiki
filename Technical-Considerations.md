## Technical Considerations

> [!important]
TL:DR - Do not modify the coArchi2 Git repo or its files manually. If you do you will probably corrupt the model.

- coArchi2 uses Git but this doesn't mean that it uses all of Git's features nor does it mean that you can add things to it. For example, Pull Requests and GPG commit signing are not supported.
- coArchi2 does not used text-based comparison for model files, it uses EMFCompare
- coArchi2 manages diffs internally so that the model doesn't get corrupted. Do not attempt to manually resolve it.
- The model is stored in a file named `model.archimate` in the repo's root directory. Do not move or rename it.
- Any model images are stored in an `images` sub-directory. Do not move or rename it.
- Don't add additional files into the Git repo as these are not managed by coArchi2

If you do decide to interfere with any of the above please don't then open a GitHub issue when it breaks.

Also, if you don't agree with any of the above design decisions feel free to fork coArchi2 to create your own version. This stuff is free and open source and my obligation to you is zero (I shouldn't have to keep reminding people of this).
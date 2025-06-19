## Technical Considerations

TL:DR - Do not mess with the coArchi2 Git repo manually

- coArchi2 uses Git but this doesn't mean that it uses all of Git's features nor does it mean that you can add things to it
- For example, Pull Requests and commit GPG signing are not supported
- Do not mess with the Git repo manually. coArchi2 manages the model so that it doesn't get corrupted.
- The model is named `model.archimate` in the root directory so comparisons work. Do not move it.
- Don't add additional files into the Git repo as these are not managed by coArchi2

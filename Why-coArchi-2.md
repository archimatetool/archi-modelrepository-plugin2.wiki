### coArchi 1 and GRAFICO

coArchi version 1 began life in 2017 as a development of the [GRAFICO](https://github.com/archi-contribs/archi-grafico-plugin) project.

GRAFICO is a way to persist an Archi model as a collection of XML files (one file per Archi object or view). The resulting files can then be tracked and merged using standard Git operations. GRAFICO was extended and refined as part of coArchi version 1.

When an Archi model is saved it is saved in a single `.archimate` file (in XML format). However, in coArchi 1 the model is also saved as a collection of XML files just before an underlying Git operation is performed - Clone, Commit, Pull, Push, Merge, Checkout and so on. Conversely, this collection of XML files is loaded and 
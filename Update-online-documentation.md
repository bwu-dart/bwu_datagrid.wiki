**outdated**

# Prerequisites
## Folder structure
check out the following repositories in the same directory under the following names:
* bwu_datagrid (bwu_datagrid master branch)
* bwu_datagrid_ghpages (**gh-pages** branch)
<!-- The script ```polymer_elements/tool/generate_docs.sh``` generates dartdoc in polymer_elements_ghpages/docs and expects that the directory polymer_elements_ghpages is a sibling of polymer_elements.
The dartdoc for polymer_ui_elements is generated from the same script and the script therefore needs to access   this directory as well. (polymer_ui_elements has it's own tool/generate_docs.sh but this script is not used to create github pages).
-->

# Update procedure
## update dartdoc
```bash
cd bwu_datagrid
tool/generatedocs.sh
cd ../bwu_datagrid_ghpages
git add -A
git commit -m "update message"
git push origin gh-pages
```
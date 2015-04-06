#DotNet 10.2.6 Release Sanity 

####System Requirement 
https://developers.arcgis.com/net/desktop/guide/system-requirements.htm 

###Level 1 sanity
####what to test
Listed as issues in [dotnet-test-report](https://devtopia.esri.com/runtime/dotnet-test-reports/issues) repo.
Each day, test at least one API. Make sure to **closed** the issue and mark as **pass/fail** when you are done. Next time reopen the issue. This way, the Jenkins will be able to generate test report, more info to follow. 

**Desktop**: Search milestone "ReleaseSanity-1026-Desktop-Win81x64", [link](https://devtopia.esri.com/runtime/dotnet-test-reports/issues?q=is%3Aissue+milestone%3AReleaseSanity-1026-Desktop-Win81x64+is%3Aopen). 

**Store**: Search milestone "ReleaseSanity-1026-Store-Win81x64", [link](
https://devtopia.esri.com/runtime/dotnet-test-reports/issues?q=is%3Aissue+milestone%3AReleaseSanity-1026-Store-Win81x64+is%3Aopen)

**Phone**:Search milestone "ReleaseSanity-1026-Phone-Win81x64", [link](https://devtopia.esri.com/runtime/dotnet-test-reports/issues?q=is%3Aissue+milestone%3AReleaseSanity-1026-Phone-Win81x64+is%3Aclosed) 

####how to test 
Sample location: All dotnet samples are located at esri public GitHub site [arcgis-runtime-samples-dotnet](https://github.com/Esri/arcgis-runtime-samples-dotnet) repo. All samples for 10.2.6 are under **v-next** branch. Download or clone the sample to your test machine. Note: if you download samples using "download zip", you will need a separate download for sample data, locate in [arcgis-runtime-samples-data](https://github.com/Esri/arcgis-runtime-samples-data) repo. 

Run sample application: see instruction from [here](https://github.com/Esri/arcgis-runtime-samples-dotnet/tree/v.next) in readme section.

Report Issues: Comment under the issue with error message and steps to repo, and make sure to mention @pree6725. 

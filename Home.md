Welcome to the MsMeeseeks.DIE wiki!

Tutorial for syncing MsMeeseeks.DIE (referred to as just "MsMeeseeks" from now on) to the current state of MrMeeseeks.DIE (referred to as just "MrMeeseeks" from now on).

0. Copy all sources of MrMeeseeks' Main project to MsMeeseeks' Main project.
   - Tip: Go to Main folder, delete "obj"- & "bin"-folder, select everything and copy
0. Copy the generated Container from "MrMeeseeks.DIE/Main/obj/GeneratedFiles/MsMeeseeks.DIE/MsMeeseeks.DIE.SourceGenerator/MrMeeseeks.DIE.MsContainer.MsContainer.g.cs"
to "MsMeeseeks.DIE/Main/MsContainer/MrMeeseeks.DIE.MsContainer.MsContainer.g.cs"
   - This way the container is added manually to MsMeeseeks, so it doesn't require MrMeeseeks as a dependency
0. Remove the dependency to MsMeeseeks from the Main's csproj-file in MsMeeseeks
0. Remove all attributes in "Main/MsContainer/MarkerInterfaces.cs" & "Main/MsContainer/MsContainer.cs"
0. Do a full text search & replace of "MrMeeseeks" with "MsMeeseeks" in the MsMeeseeks solution.
0. Do a full text search & replace of "MrMeeseeks" with "MsMeeseeks" in the file "MsMeeseeks.DIE/Main/MsContainer/MrMeeseeks.DIE.MsContainer.MsContainer.g.cs" separately.
   - I don't know why, but Rider on my machine leaves that file out in the previous step.
0. For each other MrMeeseeks dependency (like MrMeeseeks.Visitor) do a full text search & replace of "MrMeeseeks.xy" (e.g. "MrMeeseeks.Visitor") with "MrMeeseeks.Visitor" (e.g. "MsMeeseeks.Visitor") in the MsMeeseeks solution.
0. Commit changes in MsMeeseeks.
0. Build to check everything works.
0. Amend & commit if necessary, and push.
0. Tag current commit with a new version and push the tag.

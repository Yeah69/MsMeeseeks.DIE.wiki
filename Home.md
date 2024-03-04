Welcome to the MsMeeseeks.DIE wiki!

Tutorial for syncing **Ms**Meeseeks.DIE (referred to as just "**Ms**Meeseeks" from now on) to the current state of **Mr**Meeseeks.DIE (referred to as just "**Mr**Meeseeks" from now on).

0. Copy all sources of **Mr**Meeseeks' Main project to **Ms**Meeseeks' Main project.
   - Tip: Go to Main folder, delete "obj"- & "bin"-folder, select everything and copy
0. Copy the generated Container from "**Mr**Meeseeks.DIE/Main/obj/GeneratedFiles/**Ms**Meeseeks.DIE/**Ms**Meeseeks.DIE.SourceGenerator/**Mr**Meeseeks.DIE.**Ms**Container.**Ms**Container.g.cs"
to "**Ms**Meeseeks.DIE/Main/**Ms**Container/**Mr**Meeseeks.DIE.**Ms**Container.MsContainer.g.cs"
   - This way the container is added manually to **Ms**Meeseeks, so it doesn't require **Mr**Meeseeks as a dependency
0. Remove the dependency to **Ms**Meeseeks from the Main's csproj-file in **Ms**Meeseeks
0. Remove all attributes in "Main/**Ms**Container/MarkerInterfaces.cs" & "Main/**Ms**Container/**Ms**Container.cs"
0. Do a full text search & replace of "**Mr**Meeseeks" with "**Ms**Meeseeks" in the **Ms**Meeseeks solution.
0. Do a full text search & replace of "**Mr**Meeseeks" with "**Ms**Meeseeks" in the file "**Ms**Meeseeks.DIE/Main/**Ms**Container/**Mr**Meeseeks.DIE.**Ms**Container.**Ms**Container.g.cs" separately.
   - I don't know why, but Rider on my machine leaves that file out in the previous step.
0. For each other **Mr**Meeseeks dependency (like **Mr**Meeseeks.Visitor) do a full text search & replace of "**Ms**Meeseeks.xy" (e.g. "**Ms**Meeseeks.Visitor") with "**Mr**Meeseeks.Visitor" (e.g. "**Mr**Meeseeks.Visitor") in the **Ms**Meeseeks solution.
0. Commit changes in **Ms**Meeseeks.
0. Build to check everything works.
0. Amend & commit if necessary, and push.
0. Tag current commit with a new version and push the tag.

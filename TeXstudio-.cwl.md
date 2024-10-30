В редакторе TeXstudio для активации автодополнения и отключения подсветки команд как "некорректных" можно добавить файл `~/.config/texstudio/completion/user/class-bmstu-iu8.cwl` (или в Windows --- `%appdata%\texstudio\completion\user\class-bmstu-iu8.cwl`) со следующим содержанием:
```sh
#include:biblatex
#include:biblatex-gost
#include:glossaries
#include:glossaries-extra
#include:listings
#include:graphicx
\structure{structure element%title}
\theme{theme%text}
\discipline{name%text}
\version{number}
\student{name%text}
\group{text}
\supervisor{name%text}
\faculty{name%text}{code%text}
\department{name%text}{code%text}
\researchConsultant{name%text}
\designConsultant{name%text}
\technologicalConsultant{name%text}
\economicsConsultant{name%text}
\lawsConsultant{name%text}
\normController{name%text}
\studentFullName{full name%text}
\profile{profile code%text}
\speciality{text}
\specialization{text}
\supervisorWithDegree{name%text}
\noscorefield
\abstract
\tableofcontents
\introduction
\conclusion
\appendix
\appendixsection{title}
# codelisting environment
\begin{codelisting}#V\env
\end{codelisting}#V\env
```

После создания файла нужно перезапустить TeXstudio и принудительно включить class-bmstu-iu8.cwl
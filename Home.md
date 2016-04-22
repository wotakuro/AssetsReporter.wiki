# How does analyze works
![](https://wotakuro.github.io/AssetsReporter/wiki_image/ResultStructImage.png)

If analysis runs on UnityEditor, result file created in "AssetsReport/result".
Each of type create below javascript file.
- texture => report_texture.js
- model   => report_model.js
- audio   => report_audio.js

Javascript file include information of all assets.


#How to view analysis result
![](https://wotakuro.github.io/AssetsReporter/wiki_image/ReportView.png)

Each html file import result.
Process of showing result is in html file(script tag). 
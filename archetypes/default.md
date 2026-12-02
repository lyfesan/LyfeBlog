+++
date = '{{ .Date }}'
archives = ['{{ dateFormat "2026/01" .Date }}']
draft = true
title = '{{ replace .File.ContentBaseName "-" " " | title }}'
+++

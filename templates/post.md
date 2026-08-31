---
<%*
  let title = tp.file.title;
  if (title.startsWith("Untitled")) {
    title = (await tp.system.prompt("Title")) || title;
  }
  const slug = title
    .normalize("NFKD")
    .toLowerCase()
    .replace(/[^a-z0-9]+/g, "-")
    .replace(/(^-|-$)/g, "");
  const folder = `content/posts/${slug}`;
  if (!app.vault.getAbstractFileByPath(folder)) {
    await app.vault.createFolder(folder);
  }
  await tp.file.move(`${folder}/index`);
%>
title: <% title %>
date: <% tp.date.now() %>
description:
draft: true
---

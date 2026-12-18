---
layout: default
title: 陈驰的开源项目
keywords: 开源,open-source,GitHub,开源项目
description: 陈驰在 GitHub 上维护的开源项目。
permalink: /open-source/
---

{% if site.github.public_repositories %}
{% assign sorted_repos = site.github.public_repositories | where_exp: "repo", "repo.fork != true" | sort: 'stargazers_count' | reverse %}
{% endif %}

<section class="container">
    <header class="text-center">
        <h1>{{ page.title }}</h1>
        <p class="lead"><a href="https://github.com/{{ site.github_username }}?tab=repositories">在 GitHub 上查看 @{{ site.github_username }} 的全部仓库</a></p>
    </header>
    <div class="repo-list">
        {% for repo in sorted_repos %}
        <a href="{{ repo.html_url }}" target="_blank" class="one-third-column card text-center">
            <div class="thumbnail">
                <div class="card-image geopattern" data-pattern-id="{{ repo.name }}">
                    <div class="card-image-cell">
                        <h3 class="card-title">
                            {{ repo.name }}
                        </h3>
                    </div>
                </div>
                <div class="caption">
                    <div class="card-description">
                        <p class="card-text">{{ repo.description }}</p>
                    </div>
                    <div class="card-text">
                        <span class="meta-info" title="{{ repo.stargazers_count }} stars">
                            <span class="octicon octicon-star"></span> {{ repo.stargazers_count }}
                        </span>
                        <span class="meta-info" title="{{ repo.forks_count }} forks">
                            <span class="octicon octicon-git-branch"></span> {{ repo.forks_count }}
                        </span>
                        <span class="meta-info" title="Last updated：{{ repo.updated_at }}">
                            <span class="octicon octicon-clock"></span>
                            <time datetime="{{ repo.updated_at }}">{{ repo.updated_at | date: '%Y-%m-%d' }}</time>
                        </span>
                    </div>
                </div>
            </div>
        </a>
        {% else %}
        <ul>
            {% for project in site.data.links %}
            <li><a href="{{ project.url }}">{{ project.name }}</a></li>
            {% endfor %}
        </ul>
        {% endfor %}
    </div>
</section>

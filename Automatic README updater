#!/usr/bin/env python3
"""
Refresh selected live GitHub numbers in the existing README.md.
Keeps the original HTML/design intact. No third-party packages required.
"""
import json
import os
import re
import urllib.request

USERNAME = "rchbob"
README_PATH = "README.md"
API = "https://api.github.com"


def github_get(path):
    headers = {
        "Accept": "application/vnd.github+json",
        "User-Agent": "readme-auto-updater",
        "X-GitHub-Api-Version": "2022-11-28",
    }
    token = os.getenv("GITHUB_TOKEN")
    if token:
        headers["Authorization"] = f"Bearer {token}"
    req = urllib.request.Request(API + path, headers=headers)
    with urllib.request.urlopen(req, timeout=30) as response:
        return json.load(response)


def replace_once(text, pattern, replacement, label):
    updated, count = re.subn(pattern, replacement, text, count=1, flags=re.S)
    if count:
        print(f"Updated: {label}")
    else:
        print(f"Skipped (pattern not found): {label}")
    return updated


def main():
    with open(README_PATH, "r", encoding="utf-8") as f:
        readme = f.read()

    user = github_get(f"/users/{USERNAME}")
    repos = github_get(f"/users/{USERNAME}/repos?per_page=100&type=owner&sort=updated")

    # Count public repositories and their stars (excluding forks).
    own_repos = [r for r in repos if not r.get("fork", False)]
    repo_count = user.get("public_repos", len(own_repos))
    stars = sum(r.get("stargazers_count", 0) for r in own_repos)
    followers = user.get("followers", 0)

    # Update the recruiter signal row.
    readme = replace_once(
        readme,
        r"(<td width=\"33%\" valign=\"top\"><h3>Public proof</h3><p>).*?(</p></td>)",
        rf"\g<1>{repo_count} repositories · {stars} stars\g<2>",
        "public proof summary",
    )

    # Update the four proof-at-a-glance values while preserving their labels.
    readme = replace_once(
        readme,
        r"(<td width=\"25%\" align=\"center\"><strong>).*?(</strong><br /><sub>Repositories</sub></td>)",
        rf"\g<1>{repo_count}\g<2>",
        "repository count",
    )
    readme = replace_once(
        readme,
        r"(<td width=\"25%\" align=\"center\"><strong>).*?(</strong><br /><sub>Stars</sub></td>)",
        rf"\g<1>{stars}\g<2>",
        "star count",
    )
    readme = replace_once(
        readme,
        r"(<td width=\"25%\" align=\"center\"><strong>).*?(</strong><br /><sub>Followers</sub></td>)",
        rf"\g<1>{followers}\g<2>",
        "follower count",
    )

    # Update project star counts for the two repositories featured in the README.
    repo_by_name = {r["name"].lower(): r for r in repos}
    for repo_name in ("EVRP-tool", "sds-chemical-stock-manager"):
        repo = repo_by_name.get(repo_name.lower())
        if not repo:
            print(f"Skipped (repository not found): {repo_name}")
            continue
        count = repo.get("stargazers_count", 0)
        # Replace the star number only in the matching repository's nearby metadata.
        pattern = (
            r'(<a href="https://github\.com/rchbob/'
            + re.escape(repo_name)
            + r'">'
            + re.escape(repo_name)
            + r'</a>.*?<sub>[^<]*?⭐ )\d+'
        )
        readme, n = re.subn(pattern, rf"\g<1>{count}", readme, count=1, flags=re.S)
        print(f"Updated project stars: {repo_name}" if n else
              f"Skipped project stars (pattern not found): {repo_name}")

    with open(README_PATH, "w", encoding="utf-8") as f:
        f.write(readme)

    print("README refresh completed. Original layout and text were preserved.")


if __name__ == "__main__":
    main()

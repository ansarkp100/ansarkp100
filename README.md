
name: Generate GitHub Profile Cards

on:
  schedule:
    - cron: "0 0 * * *"
  workflow_dispatch:

permissions:
  contents: write

jobs:
  generate:
    name: Generate Profile Statistics
    runs-on: ubuntu-latest

    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4

      - name: Generate Profile Cards
        uses: seijikohara/profile-cards-action@v1
        with:
          github-token: ${{ secrets.GITHUB_TOKEN }}
          username: ansarkp100
          cards: overview,languages,contributions,momentum,rhythm
          output-dir: assets
          themes: light,dark
          palette: green
          font: Roboto
          mono-font: Roboto Mono
          language-limit: 8
          commit: true
          commit-message: "chore(profile): update GitHub statistics"

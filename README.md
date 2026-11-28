# ExchangeApp

A Windows desktop currency converter built with **C#, .NET 9 and Windows Forms**. It uses the **official exchange rates published by the Bank of Albania**.

> Early learning project · 01/2025

<!-- ![Screenshot](docs/screenshot.png) -->

## Features

- Fetches the latest official exchange rates from the Bank of Albania website
- Parses the rates table from the HTML page with **HtmlAgilityPack**
- Converts an amount between any two supported currencies

## Tech Stack

C# · .NET 9 · Windows Forms · HttpClient · HtmlAgilityPack

## Run Locally

1. Clone the repository and open `ExchangeApp.sln` in Visual Studio
2. Start the app (F5). An internet connection is required to fetch the rates

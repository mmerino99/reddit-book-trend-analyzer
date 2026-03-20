# reddit-book-trend-analyzer

Reddit Book Trend Analyzer
Project Overview
The Reddit Book Trend Analyzer is an open-source data science tool designed to identify and rank the most discussed literature across Reddit's largest bibliophile communities. By analyzing organic conversations in subreddits like r/books and r/suggestmeabook, this tool bypasses commercial bestseller lists to show what people are actually reading and recommending in real-time.

Technical Stack
The application is built using Python 3.11+ and leverages the PRAW (Python Reddit API Wrapper) for efficient, rate-limit-compliant data ingestion. For the core logic, we utilize spaCy, a professional-grade Natural Language Processing (NLP) library, specifically using its Named Entity Recognition (NER) models to distinguish book titles and authors from general conversational text. Data persistence is handled via a PostgreSQL database to allow for longitudinal trend mapping over weeks and months.

Why not Devvit?
This project requires computational resources that exceed the current limitations of the Devvit sandbox. Specifically, the memory footprint required to load high-accuracy NLP transformer models (like en_core_web_trf) and the need for a persistent, external relational database for historical trend analysis make a standalone integration via the Reddit Data API necessary.

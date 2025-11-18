# Demo data strategy
## Overview
Comprehensive mock data generation system using Django management command (`create_mock_data`) that produces realistic, reproducible test/demo data for the Zero Waste application.

## Key Features
- **Curated Content**: 50+ recycling tips, achievements, post captions, and comments themed around sustainability
- **Realistic Relationships**: Activity-based follow network (active users get more followers), natural engagement patterns
- **Reproducible Generation**: Seed support (`--seed=42`) for deterministic output
- **Flexible Modes**: Generate full dataset or target specific types (users, posts, follows, wastes, tips, challenges)
- **Safe Testing**: Dry-run mode (`--dry-run`) validates without persisting
- **Domain Logic**: Waste-type weighted distribution, points/CO₂ calculations, challenge participation

## Usage Examples
```bash
# Full dataset (default: 100 users, 100 posts, 30 tips, etc.)
python manage.py create_mock_data

# Small reproducible test set
python manage.py create_mock_data --num-users=20 --num-posts=30 --seed=42

# Validate without saving
python manage.py create_mock_data --dry-run --seed=test

# Generate only follow relationships
python manage.py create_mock_data --mode=follows --num-users=50
```

## Test Account
Every generation includes: `test_user` / `test@gmail.com` / `test123` with guaranteed followers/following

## Configuration
6 modes (full, users, posts, follows, wastes, tips, challenges) × 10+ CLI options for complete control over data volume and characteristics

## Summary
Our demo data strategy consists of a configurable `create_mock_data` script. It can generate any number of relevant instances of any type that we can specify the type of. This approach allows us to worry less about test data corruption and allows us to have less overhead on data creation. We will keep on improving this script as we develop new features for our application. For specific cases we will resort to adding data manually on top of the generated data for the case; since, automating it would require more overhead than we can afford to.

# Demo cases

    ...

# Demo plan (presentation flow, key scenarios)

    ...

# Status of software requirements compliance

...


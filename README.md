# instagram-reels-ai-recommender
End-to-end Instagram Reels AI recommendation system built step-by-step.

## Progress Log
### Week 1-2: Data Collection & Processing (Completed)
- Built a persistent SQLite database (`reels_data.db`) from KuaiRec (`4.67M` watch history rows, daily video stats, and categories).
- Handled `3.89%` missing timestamps with `is_time_missing` flag and capped `watch_ratio` outliers at `5.0`.
- Extracted real engagement metrics (`likes`, `shares`, `saves`, `completion_rate`) and analyzed `watch_status` (32.4% full, 52.4% partial, 15.2% skipped), Weekday vs Weekend peak hours, and trending `music_id` tracks.

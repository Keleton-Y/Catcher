# README

## ABSTRACT
Top-*k* Publish/Subscribe (TkPS) service is widely studied in spatial database, with various cache-based methods proposed to address its efficiency challenge in top-*k* result maintenance. These methods require in-depth exploration of relationships between cache updates and different factors (e.g., data distribution) to optimize cache performance. However, there is currently no system available that assists developers in conducting comprehensive cache analyses within TkPS services. We therefore introduce *Catcher*, a multi-functional cache analysis system designed for TkPS services. It not only enables users to intuitively analyze the entire maintenance process of top-*k* results but also aids in identifying bottlenecks and potential optimization spaces of caches. Catcher provides two user-friendly interfaces that allow users to employ simple and easy-to-use consoles to perform statistical analysis. Furthermore, Catcher offers the real-time evaluation of cache-based methods, providing users with instant analysis. We have demonstrated the usability of Catcher in real-world datasets, and a short video of our demonstration can be found at https://youtu.be/qI81HoypB0w

## How to Install and Run Catcher

1. [Download the source code](https://github.com/Keleton-Y/Catcher/raw/refs/heads/main/Catcher.zip) and extract `Catcher.zip`.
2. Open the `Catcher` directory and run the following commands.

   ```bash
   conda env create -f conda_env.yml
   conda activate vldb-cache-analysis
   python run_server.py
   ```

3. Open [http://127.0.0.1:8080](http://127.0.0.1:8080) in your browser.

## Additional Notes

To run the simulator on your own TkPS dataset, place `messages.csv` and `subscriptions.csv` in `service/data/` before starting Catcher.

## Changelog

**2026-12-29** Migrated model training from TensorFlow to PyTorch and fixed several bugs.

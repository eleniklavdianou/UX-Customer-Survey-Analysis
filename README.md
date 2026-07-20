-- ==========================================================
-- UX PROJECT: CUSTOMER SURVEY ANALYSIS
-- ==========================================================

-- ΕΡΩΤΗΜΑ 1: Το «Σημείο Καμπής» της Αναμονής (The Churn Point)
-- Σκοπός: Εντοπισμός της κατηγορίας αναμονής όπου καταρρέει η ικανοποίηση.
SELECT 
    waiting_time_raw,
    ROUND(AVG(scale_wait::numeric), 2) AS average_satisfaction
FROM customer_survey
GROUP BY waiting_time_raw;

-- ΕΡΩΤΗΜΑ 2: Το κόστος των λαθών στο Retention (Service Recovery Paradox)
-- Σκοπός: Σύγκριση ικανοποίησης παραγγελίας ανάλογα με την ύπαρξη λάθους.
SELECT 
    order_errors,
    ROUND(AVG(order_status_scale::numeric), 2) AS average_retention
FROM customer_survey
GROUP BY order_errors;

-- ΕΡΩΤΗΜΑ 3: Ποιο πρόβλημα «πονάει» περισσότερο; (Feature Prioritization)
-- Σκοπός: Σύγκριση γενικών δεικτών για data-driven προτεραιότητες στο Figma.
SELECT 
    ROUND(AVG(order_status_scale::numeric), 2) AS average_retention,
    ROUND(AVG(scale_wait::numeric), 2) AS average_satisfaction
FROM customer_survey;

## Method 2. Retrieve the observation times using the MER final catalogue in ESA Archive

This method retrieves the reference, first, and last observation dates and times associated with a given object ID using the `dr1.mer_final_catalogue` metadata table (Level 2).

The query performs the following operations:

1. Retrieves the spectrum information associated with the selected object ID from `dr1.spectra_source`.
2. Extracts the tile index from the last component of `datalabs_path` using `SUBSTRING()`.
3. Converts `tile_index_list` into a string using `CAST()` and identifies the corresponding tile using `LIKE`.
4. Joins the two metadata tables and retrieves the reference, first, and last observation dates and times.

The entire procedure can be performed using a single ADQL query in the [ESA Euclid Science Archive](https://eas.esac.esa.int/sas/), without requiring Python, ESA Datalabs, or downloading FITS files.

### ADQL query

```sql
SELECT DISTINCT
    dr1spe.source_id,
    dr1spe.datalabs_path,
    dr1spe.file_name,
    dr1spe.hdu_index,
    dr1spe.lambda_range,
    CAST(
        SUBSTRING(dr1spe.datalabs_path, 47)
        AS BIGINT
    ) AS tile_index,
    mer.tile_index_list,
    mer.reference_observation_date_time,
    mer.first_observation_date_time,
    mer.last_observation_date_time
FROM dr1.spectra_source AS dr1spe
JOIN dr1.mer_final_catalogue AS mer
    ON CAST(mer.tile_index_list AS VARCHAR(1000))
    LIKE CONCAT(
        CONCAT('%', SUBSTRING(dr1spe.datalabs_path, 47)),
        '%'
    )
WHERE dr1spe.source_id = 2753991741663392196
```

To retrieve the observation times for a different object, simply replace the `source_id` in the last line with the desired object ID.

**Notes:**

- `SELECT DISTINCT` removes identical rows across all selected columns. Separate RGS and BGS entries are retained.
- `SUBSTRING()` assumes a consistent directory path structure.
- `LIKE` performs substring matching rather than exact list membership matching.
- The retrieved observation times are associated with the MER tile, rather than directly with the individual spectral dithers, as in Method 1.

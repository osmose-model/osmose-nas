# osmose-nas

Workflows for downloading, managing and processing scientific datasets and preparing OSMOSE model inputs on the NAS.

- `config/`: shared configuration.
- `download/`: data download and synchronisation scripts.
- `processing/`: data processing scripts.
- `osmose/`: OSMOSE-specific input preparation.
- `utils/`: reusable functions and utilities.

NAS paths are defined in `config/paths.sh`. Source this file before running workflows that require these paths. Keep datasets, credentials, temporary files and logs outside the repository.

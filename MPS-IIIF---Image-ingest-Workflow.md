[![](https://mermaid.ink/img/pako:eNp1VdFu2zgQ_JWFnhTDPqNJn4wiRRMnjq9NL1elT3FxWFErm2eKFEiqvlzRf78lRdkKrvFTKM7OkjPDzY9MmIqyRVYrcxA7tB4elxsN_PtweU-VRLhHjVtqSHv48LCGGdw_FLDWW3L-W0K-eXr4o3hcwLph5DeYzS7hKo8LkA66VhmsqILamgb8jkAYpUh4aTRI7cnWKAjelfZSmM46cvMJf160-8lcBhL3bs57Z32zq0h_faJ3ZCUq-S9VCXEdEXG_SHsYevW7riu3Ftvdq4DwK9_kN_94i8JDLRWdjXcie3mRF_idXLozfP3yaQrXp2utly-WvA3exLsv0WOJ7gXnRc95nn-NUgVocQHfg_jBgsIbS2lLKHTuF7VvR7XBoE-PxascrWF5pd4O2KtO7Mm7MxjRvo20H8_zFWmy6AnCoaFBLWt2PpQ60sd268-rm-IR-EskD152LrRQ3s2klPVMxsRAi2LPgkVHAyoEB5CJHMsZBYqWw2QSyhWBsdB0ystW0WQCnVUcmYiryiNJsGIUy0QRsIE5bPxtyuhJ11bhLs6j7xzUCrdTbrU1htPJnVyDSo3iOQ4e322TIrJ8Wt0c454-Rb1u85HpMZthwdEPPgziLGLU5__L-qnti8DfRuZVHlsO-vdVw-ovWU0SehXRd0fbqnEMj-4Joz1KHQzqX1iqvuurz5_m3A1cS0LWUpz0XMDSwIFgFwQ_fnX9y2ad38er_dmRfY4eBdmT1jEwXFSD9A4qo4OdTIXKElbPsNfmAIcd-lgYWdESbE0KaknTsW3sWtM6SKkKfViDSWz_mSjmEgVLzFMrGFvJuiYbZljisORaFprcaSqFnAwptUaQc7_Nk7t35yzMGMAZLPklBTLqx03-hVrD45Os5X7B78h5H4fm0C3JvI4lv-e3nLaSHwSwN4HqKPVB-h1oAwJbLKWSXpJ7f_b6WWKAT4f52E9HF-cOx5D6WTaM4F882PhQsG153YsXDj_EhRtn06wh26Cs-H_Fj3CQTcaQhjbZgv-s0O432Ub_ZFz_xG4qyRMnW9SoHE0z7LwpnrXIFt52NICWEnkWNwn18z-TuyV0)](https://mermaid.live/edit#pako:eNp1VdFu2zgQ_JWFnhTDPqNJn4wiRRMnjq9NL1elT3FxWFErm2eKFEiqvlzRf78lRdkKrvFTKM7OkjPDzY9MmIqyRVYrcxA7tB4elxsN_PtweU-VRLhHjVtqSHv48LCGGdw_FLDWW3L-W0K-eXr4o3hcwLph5DeYzS7hKo8LkA66VhmsqILamgb8jkAYpUh4aTRI7cnWKAjelfZSmM46cvMJf160-8lcBhL3bs57Z32zq0h_faJ3ZCUq-S9VCXEdEXG_SHsYevW7riu3Ftvdq4DwK9_kN_94i8JDLRWdjXcie3mRF_idXLozfP3yaQrXp2utly-WvA3exLsv0WOJ7gXnRc95nn-NUgVocQHfg_jBgsIbS2lLKHTuF7VvR7XBoE-PxascrWF5pd4O2KtO7Mm7MxjRvo20H8_zFWmy6AnCoaFBLWt2PpQ60sd268-rm-IR-EskD152LrRQ3s2klPVMxsRAi2LPgkVHAyoEB5CJHMsZBYqWw2QSyhWBsdB0ystW0WQCnVUcmYiryiNJsGIUy0QRsIE5bPxtyuhJ11bhLs6j7xzUCrdTbrU1htPJnVyDSo3iOQ4e322TIrJ8Wt0c454-Rb1u85HpMZthwdEPPgziLGLU5__L-qnti8DfRuZVHlsO-vdVw-ovWU0SehXRd0fbqnEMj-4Joz1KHQzqX1iqvuurz5_m3A1cS0LWUpz0XMDSwIFgFwQ_fnX9y2ad38er_dmRfY4eBdmT1jEwXFSD9A4qo4OdTIXKElbPsNfmAIcd-lgYWdESbE0KaknTsW3sWtM6SKkKfViDSWz_mSjmEgVLzFMrGFvJuiYbZljisORaFprcaSqFnAwptUaQc7_Nk7t35yzMGMAZLPklBTLqx03-hVrD45Os5X7B78h5H4fm0C3JvI4lv-e3nLaSHwSwN4HqKPVB-h1oAwJbLKWSXpJ7f_b6WWKAT4f52E9HF-cOx5D6WTaM4F882PhQsG153YsXDj_EhRtn06wh26Cs-H_Fj3CQTcaQhjbZgv-s0O432Ub_ZFz_xG4qyRMnW9SoHE0z7LwpnrXIFt52NICWEnkWNwn18z-TuyV0)

    flowchart TD
        A>Media Management API - MPS Ingest]
        A1[POST: Image] --> B(Image is uploaded from the collection interface <br>courses/*int:pk*/images</br>)
        B --> C(Image is serialized)
        C --> ImageSerialization
        subgraph ImageSerialization
            b1(Extract file)
            b1 --> b3(Saves: Image URL, Collection ID, Collection URL to the Database)
            b3 --> b2(Upload to S3 via MediaStoreUpload class)
            b3 --> b4(Upload to MPS LTS S3 via MediaStoreUpload pointing to MPS Buckets) 
            b4 --> K2(Generate base manifest to send to MPS INGEST endpoint<br>using lts-iiif-ingest package</br><br>POST and save the image **single or multiple** url in the db</br><br>Save MPS Ingest image url and MPS job ID, update status flag, **good for small collection</br>)
        end

        D[GET: Image]
        D --> F(Collection is selected via endpoint: <br>/courses/*int:pk*/collections</br>)
        F --> G(GET: manifest/*int:manifest_id*)
        G --> H(Generated Collection manifest containing images)
        H --> H2[/GET specific image url: Do we have image urls from MPS? <br>Query the job status to see if its done** we already know what the urls are going to be, status flag **mps ingest job id** <br>Need to account for different status responses from the MPS ingest process./]
        H2 -- MPS ingest in bad state --> I(Report error via the MM API response)
        I --> J(Fallback on static image with no capabilities?)
        H2 -- MPS ingest in good state --> K(Images URL is extracted from MPS INGEST endpoint and appended to the manifest)

# Abstracting Potential Reviewers Emails

## Background & Rationale:

When submitting your papers to biomedical journals, the submission system might request “suggested reviewers”. In some journals, this step is mandatory, needing the input of this information which typically includes the name, affiliation, and email address of the suggested reviewer. While some journals may request a limited number of suggestions (e.g., three or four), others may request up to ten.

If this is a field in which you have experience or are acquainted with several individuals who may be willing to serve as reviewers, providing their information may not pose a significant challenge. However, if this is a novel field, you may not be familiar with many names or simply prefer not to burden your colleagues with this potential task. In such cases, you may need to swiftly identify a few potential reviewer suggestions.

A convenient solution is to obtain the contact information of the authors of the papers you have cited in your manuscript. Arguably, if you have cited their work, it is likely that they are experts in this field and may be willing to serve as a reviewer. Additionally, if these are unfamiliar names, this would also assist in compiling a list of unbiased reviewers without conflicts of interest who can review your work.

This application will assist you in obtaining a list of potential “suggested reviewers”. Simply paste the list of references from your manuscript, and it will output the names of the authors and their emails and affiliations when available in PubMed. Copy the names, email addresses, and affiliation information when submitting your manuscript.

This solution has been implemented: <https://huggingface.co/spaces/rodrigocarrillo/ReviewersEmail>

<img width="1894" height="934" alt="Screenshot 2026-01-15 at 6 59 31 PM" src="https://github.com/user-attachments/assets/ac532fa6-7dc6-4c2c-8fca-d31025b9a89e" />


## Instructions:

1.  Paste the list of references from your manuscript. The references can be in any format. The system should be able to identify the titles to run a PubMed search to check when the email address is available.
2.  PubMed Delay. To be considered with the PubMed API, consider giving at least five seconds between each call. This may make your request take longer, but it will be considerate with the API and other users.
3.  PubMed Max Results. The number of results that will be extracted from the PubMed search.
4.  LLM max retries. If the LLM encounters an issue, it will attempt to find an answer multiple times before it throws an error.
5.  LLM retry delay. Seconds the LLM should wait between retries.

## Note:

This application utilizes the Gemini-2.5-Flash free tier, which may impose daily usage restrictions. We apologize for any inconvenience this may cause.

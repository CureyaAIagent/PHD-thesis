---
name: phd-thesis-generator
description: "Generate complete PhD thesis (280-300 pages) from source documents with <10% AI and <10% plagiarism. Creates all chapters, front matter, back matter, tables, figures, and formatted references for Nikita Pandit at Indus University."
version: "1.0.0"
author: "Nikita Pandit"
---

# =============================================================================
# PhD THESIS GENERATOR SKILL
# Candidate: Nikita Pandit | Indus University, Ahmedabad
# Thesis: "From Panchgavya to Pharmacology: Clinical Validation of Indigenous Cow Urine"
# =============================================================================

# =============================================================================
# METADATA
# =============================================================================
metadata:
  candidate:
    name: "Nikita Pandit"
    enrollment_number: "IU2175290001"
    thesis_title: "From Panchgavya to Pharmacology: Clinical Validation of Indigenous Cow Urine for Human Health Enhancement"
    supervisor: "Dr. Chetana Deoghare"
    co_supervisor: "Dr. Yogranjan Jha"
    university: "Indus University, Ahmedabad"
    department: "Department of Life Science (Clinical Research), IISHLS"
    degree: "Doctor of Philosophy"
    submission_month: "March"
    submission_year: 2026
  
  target:
    min_pages: 280
    max_pages: 300
    max_ai_percent: 10
    max_plagiarism_percent: 10
    ai_detection_tools: ["GPTZero", "Originality.ai"]
    plagiarism_tools: ["Turnitin", "Drill Bit"]

# =============================================================================
# FORMATTING SPECIFICATIONS (From PhD Thesis Manual)
# =============================================================================
formatting:
  page:
    size: "A4"
    dimensions: "297mm x 210mm"
    margins:
      top: "25-30mm"
      bottom: "25-30mm"
      left: "35-40mm"
      right: "20-25mm"
  
  font:
    main_title: ["Times New Roman", "18pt", "Bold", "Centered"]
    chapter_title: ["Times New Roman", "16pt", "Bold", "Centered"]
    section_heading: ["Times New Roman", "14pt", "Bold", "Left-aligned"]
    subsection_heading: ["Times New Roman", "12pt", "Bold", "Italic", "Left-aligned"]
    body_text: ["Times New Roman", "12pt", "Regular"]
    table_caption: ["Times New Roman", "10pt", "Bold", "Centered", "Above table"]
    figure_caption: ["Times New Roman", "10pt", "Italic", "Centered", "Below figure"]
    reference: ["Times New Roman", "10pt", "Single-spaced", "Hanging indent"]
  
  spacing:
    body: 1.5
    table: 1.0
    reference: 1.0
    before_paragraph: "3 spaces below previous line"
    paragraph_indent: "20mm from left margin"
  
  numbering:
    front_matter: "Roman numerals (i, ii, iii...)"
    main_body: "Arabic numerals (1, 2, 3...)"
    equations: "(Chapter.Equation) e.g., (2.8)"
    tables: "Table Chapter.TableNumber e.g., Table 4.1"
    figures: "Figure Chapter.FigureNumber e.g., Figure 4.1"

# =============================================================================
# PLAGIARISM AND AI PREVENTION RULES
# =============================================================================
prevention_rules:
  plagiarism:
    - rule: "No copy-paste from any source"
    - rule: "Rewrite every sentence completely"
    - rule: "Every claim must have source attribution with reference numbers"
    - rule: "Change sentence structure, word order, and synonyms"
    - rule: "Direct quotes less than 5% of thesis"
    - rule: "Client's own papers must be rewritten, not copied"
    - rule: "All chapters must pass Turnitin simulation before delivery"
  
  ai_reduction:
    techniques:
      - name: "sentence_length_variation"
        description: "Mix short (5-10 words), medium (15-20 words), and long (25-35 words) sentences"
      - name: "paragraph_length_variation"
        description: "Paragraphs of 2-8 sentences, not all same length"
      - name: "transitional_phrases"
        phrases: ["Furthermore", "In contrast", "Interestingly", "It is worth noting", "However", "Nevertheless", "Consequently", "In addition", "Moreover", "On the contrary"]
      - name: "hedging_language"
        phrases: ["suggests", "indicates", "may be attributed to", "is likely due to", "appears to", "potentially", "plausibly", "could be explained by"]
      - name: "personal_voice"
        description: "Use 'The present study found...', 'These findings suggest...', 'One might interpret...' in discussion chapters"
      - name: "avoid_ai_patterns"
        patterns: ["No 'firstly, secondly, thirdly' lists", "No repetitive paragraph starters", "No overly perfect transitions"]
  
  verification_process:
    step_1: "After each chapter, run through AI detection software"
    step_2: "Flag paragraphs with >15% AI probability for rewriting"
    step_3: "Rewrite flagged content using different structure and vocabulary"
    step_4: "Re-verify before proceeding to next chapter"
    step_5: "Final full-thesis scan before delivery"

# =============================================================================
# THESIS STRUCTURE
# =============================================================================
thesis_structure:
  front_matter:
    order: 1
    page_numbering: "Roman (i, ii, iii...)"
    items:
      - name: "Title Page"
        page: "(i) - not typed"
        template: "Annexure_I"
        generated: "after_chapters"
      - name: "Declaration"
        page: "ii"
        template: "Annexure_II"
        generated: "after_chapters"
      - name: "Plagiarism Certificate"
        page: "iii"
        template: "university_format"
        generated: "after_chapters"
      - name: "Bonafide Certificate"
        page: "iv"
        template: "Annexure_III"
        generated: "after_chapters"
      - name: "Acknowledgement"
        page: "v-vi"
        template: "acknowledgement_template"
        generated: "after_chapters"
        length: "1-2 pages"
      - name: "Abstract"
        page: "vii-ix"
        template: "abstract_template"
        generated: "after_chapters"
        length: "2-3 pages"
      - name: "Table of Contents"
        page: "x-xiv"
        generated: "auto"
      - name: "List of Tables"
        page: "xv-xvi"
        generated: "auto"
      - name: "List of Figures"
        page: "xvii-xviii"
        generated: "auto"
      - name: "List of Abbreviations"
        page: "xix-xx"
        generated: "auto"

  main_body:
    order: 2
    page_numbering: "Arabic (1, 2, 3...)"
    chapters:
      - number: 1
        title: "INTRODUCTION"
        target_pages: "15-20"
        subsections:
          - "1.1 Historical and Cultural Context of Panchgavya"
          - "1.2 The Problem Statement: Bridging Tradition and Evidence"
          - "1.3 Chemical Composition and Bioactive Potential of Cow Urine"
          - "1.4 Green Chemistry and Sustainable Utilization of Bio-Waste"
          - "1.5 Research Objectives and Hypothesis"
          - "1.6 Thesis Organization"
        source_files: ["synopsis_pages_94-95", "review_pages_43-45", "RA_paper_pages_12-13", "green_chemistry_pages_50-54"]
        tables: ["Table 1.1: Organic and Inorganic Constituents with Medicinal Functions"]
        figures: ["Figure 1.1: Levulinic Acid Extraction", "Figure 1.2: Multiple Uses of CU"]
        
      - number: 2
        title: "REVIEW OF LITERATURE"
        target_pages: "30-35"
        subsections:
          - "2.1 Classical Ayurvedic Foundations"
          - "2.2 Global Perspectives on Urine Therapy"
          - "2.3 Detailed Compositional Analysis of Cow Urine"
          - "2.4 Processing of Cow Urine and Its Impact on Bioactivity"
          - "2.5 Pharmacological Activities"
          - "2.6 Non-Medical Applications"
          - "2.7 Knowledge Gap and Need for Clinical Validation"
        source_files: ["green_chemistry_pages_44-71", "RA_paper_pages_13-16", "antimicrobial_pages_1-2", "immune_pages_7-8"]
        tables: ["Table 2.1: Inorganic Elements by ICP-MS", "Table 2.2: Summary of Key Pharmacological Studies"]
        figures: ["Figure 2.1: Schematic of CU Processing Methods"]
        
      - number: 3
        title: "MATERIALS AND METHODS"
        target_pages: "25-30"
        subsections:
          - "3.1 Study Design and Ethical Approvals"
          - "3.2 Sample Collection and Preparation"
          - "3.3 Physicochemical and Biochemical Characterization"
          - "3.4 In-Vitro Antioxidant and Reducing Power Assays"
          - "3.5 Antimicrobial and Cytotoxicity Assessment"
          - "3.6 Human Observational Study on Immune Parameters"
          - "3.7 Statistical Analysis"
        source_files: ["antimicrobial_pages_2_37_140", "immune_pages_7-9", "supporting_info_pages_84-89", "synopsis_pages_109-115"]
        equations: ["Equation 1: Urea Calculation", "Equation 2: Uric Acid Calculation", "Equation 3: Creatinine Calculation", "Equation 4: Calcium Calculation", "Equation 5: Radical Scavenged %", "Equation 6: Ferric Ion Reducing Potential %"]
        tables: ["Table 3.1: CU Samples Designation"]
        real_images: ["Red Sindhi Cow", "Urine Collection Setup", "Distillation Apparatus"]
        
      - number: 4
        title: "RESULTS AND DISCUSSION"
        target_pages: "120-140"
        subsections:
          4_1:
            title: "BIOCHEMICAL CHARACTERIZATION"
            target_pages: "20-25"
            subsections:
              - "4.1.1 Physicochemical Properties"
              - "4.1.2 Variation in Urea and Urea Nitrogen"
              - "4.1.3 Uric Acid and Creatinine Profiles"
              - "4.1.4 Electrolyte Composition"
              - "4.1.5 Total Phenolic Content"
              - "4.1.6 Discussion: Physiological State as Determinant"
            source_files: ["supporting_info_table_S1_S2", "supporting_info_figures_S1-S8"]
            tables: ["Table 4.1: Physicochemical Analysis", "Table 4.2: Biochemical Constituents (mg/dL)"]
            figures: ["Figure 4.1: Urea and Urea Nitrogen Variation", "Figure 4.2: Uric Acid and Creatinine Variation", "Figure 4.3: Calcium, Sodium, Chloride Variation", "Figure 4.4: Total Phenol Variation"]
            
          4_2:
            title: "ANTIOXIDANT AND RADICAL SCAVENGING ACTIVITY"
            target_pages: "20-25"
            subsections:
              - "4.2.1 DPPH Radical Scavenging"
              - "4.2.2 Superoxide Anion Scavenging"
              - "4.2.3 Nitric Oxide Scavenging"
              - "4.2.4 Hydroxyl Radical Scavenging"
              - "4.2.5 Ferric Ion Reducing Power"
              - "4.2.6 Discussion: Raw vs. Distilled"
            source_files: ["supporting_info_tables_S3-S8"]
            tables: ["Table 4.3: DPPH Activity", "Table 4.4: Superoxide Activity", "Table 4.5: Nitric Oxide Activity", "Table 4.6: Hydroxyl Radical Activity", "Table 4.7: Reducing Power"]
            figures: ["Figure 4.5: DPPH Graph", "Figure 4.6: Superoxide Graph", "Figure 4.7: Nitric Oxide Graph", "Figure 4.8: Hydroxyl Radical Graph", "Figure 4.9: Reducing Power Graph"]
            
          4_3:
            title: "ANTIMICROBIAL AND CYTOPROTECTIVE PROPERTIES"
            target_pages: "20-25"
            subsections:
              - "4.3.1 Antibacterial Activity"
              - "4.3.2 Cell Viability in Fibroblasts"
              - "4.3.3 Cell Viability in HepG2 Cells"
              - "4.3.4 MMP, MM, and ROS Analysis"
              - "4.3.5 Discussion: Safety and Mechanisms"
            source_files: ["antimicrobial_tables_1-5", "antimicrobial_pages_2-4_37-39_141-147"]
            tables: ["Table 4.8: Antibacterial Activity (mm)", "Table 4.9: Cell Viability - Fibroblasts", "Table 4.10: Cell Viability - HepG2", "Table 4.11: MMP, MM, ROS - Fibroblasts", "Table 4.12: MMP, MM, ROS - HepG2"]
            figures: ["Figure 4.10: Zone of Inhibition Plates", "Figure 4.11: Flow Cytometry Histograms"]
            
          4_4:
            title: "HUMAN OBSERVATIONAL STUDY ON IMMUNE PARAMETERS"
            target_pages: "25-30"
            subsections:
              - "4.4.1 Participant Demographics"
              - "4.4.2 Innate Immunity: NK Cell Activity"
              - "4.4.3 Adaptive Immunity: CD4/CD8 and IgG"
              - "4.4.4 Cytokine Profile: IL-6"
              - "4.4.5 Oxidative Stress Markers"
              - "4.4.6 Microbiome Subset Analysis"
              - "4.4.7 Safety and Acceptability"
              - "4.4.8 Discussion: Rural vs. Urban"
            source_files: ["immune_pages_7-11"]
            tables: ["Table 4.13: Participant Demographics", "Table 4.14: Innate Immunity Markers", "Table 4.15: Adaptive Immunity Markers", "Table 4.16: Cytokine Profile", "Table 4.17: Oxidative Stress Markers", "Table 4.18: Microbiome Alpha Diversity"]
            figures: ["Figure 4.12: NK Cell Activity Bar Chart", "Figure 4.13: IgG and CD4/CD8 Bar Chart", "Figure 4.14: IL-6 Levels Bar Chart", "Figure 4.15: SOD and Catalase Bar Chart", "Figure 4.16: Microbiome PCoA Plot"]
            
          4_5:
            title: "INTEGRATIVE DISCUSSION"
            target_pages: "15-20"
            subsections:
              - "4.5.1 Linking Biochemistry to Bioactivity"
              - "4.5.2 From In-Vitro to Human Translation"
              - "4.5.3 Rural vs. Urban Differences"
              - "4.5.4 Proposed Mechanistic Model"
            figures: ["Figure 4.17: Proposed Mechanistic Model"]
            
      - number: 5
        title: "OVERALL DISCUSSION"
        target_pages: "15-20"
        subsections:
          - "5.1 Integration of Biochemical and Antioxidant Findings"
          - "5.2 Integration of Antimicrobial and Cytoprotective Findings"
          - "5.3 Integration of Human Observational Findings"
          - "5.4 Comparison with Existing Literature"
          - "5.5 Proposed Mechanistic Model"
          - "5.6 Study Limitations"
        figures: ["Figure 5.1: Comprehensive Mechanistic Model"]
        
      - number: 6
        title: "CONCLUSION AND FUTURE PERSPECTIVES"
        target_pages: "10-15"
        subsections:
          - "6.1 Summary of Key Findings"
          - "6.2 Strengths of the Study"
          - "6.3 Limitations"
          - "6.4 Future Directions"

  back_matter:
    order: 3
    items:
      - name: "References"
        target_pages: "15-20"
        format: "Vancouver style, numbered sequentially"
        min_references: 150
        max_references: 200
        source_files: ["green_chemistry_pages_72-83", "antimicrobial_pages_5-6_40-41", "immune_page_11", "RA_paper_page_16"]
        
      - name: "List of Publications"
        target_pages: "1-2"
        source_files: ["page_137"]
        count: 7
        
      - name: "Vitae (Author's Biography)"
        target_pages: "1"
        includes: ["photograph", "educational_background", "research_interests", "achievements"]
        
      - name: "Appendices"
        target_pages: "10-15"
        items:
          - "Appendix A: Supplementary Tables (S1-S3)"
          - "Appendix B: Supplementary Figures (S1-S8)"
          - "Appendix C: Ethical Approval Letters"
          - "Appendix D: Informed Consent Forms (English and Hindi)"
          - "Appendix E: Participant Questionnaire"

# =============================================================================
# TEMPLATES
# =============================================================================
templates:
  Annexure_I:
    name: "Title Page"
    content: |
      [Font: Times New Roman, 18pt, Bold, Centered, 1.5 line spacing]
      FROM PANCHGAVYA TO PHARMACOLOGY: CLINICAL VALIDATION OF INDIGENOUS COW URINE FOR HUMAN HEALTH ENHANCEMENT
      
      [Font: Times New Roman, 14pt, Bold, Centered]
      A THESIS
      
      [Font: Times New Roman, 14pt, Italic, Centered]
      Submitted by
      
      [Font: Times New Roman, 14pt, Bold, Centered]
      NIKITA PANDIT
      IU2175290001
      
      [Font: Times New Roman, 14pt, Italic, Centered]
      Under guidance of
      
      [Font: Times New Roman, 14pt, Bold, Centered]
      DR. CHETANA DEOGHARE
      
      [Font: Times New Roman, 14pt, Italic, Centered]
      Co-Supervisor
      
      [Font: Times New Roman, 14pt, Bold, Centered]
      DR. YOGRANJAN JHA
      
      [Font: Times New Roman, 14pt, Centered]
      In Partial Fulfillment of the Requirements for the Degree of
      
      [Font: Times New Roman, 16pt, Bold, Centered]
      DOCTOR OF PHILOSOPHY
      
      [Insert Indus University Logo]
      
      [Font: Times New Roman, 14pt, Centered]
      DEPARTMENT OF LIFE SCIENCE (CLINICAL RESEARCH)
      INDUS INSTITUTE OF SCIENCES, HUMANITIES & LIBERAL STUDIES
      INDUS UNIVERSITY, AHMEDABAD-382115
      
      [Font: Times New Roman, 14pt, Centered]
      MARCH 2026

  Annexure_II:
    name: "Declaration"
    content: |
      [Font: Times New Roman, 14pt, Bold, Centered]
      DECLARATION
      
      [Font: Times New Roman, 12pt, Double line spacing]
      I hereby declare that the dissertation entitled "From Panchgavya to Pharmacology: Clinical Validation of Indigenous Cow Urine for Human Health Enhancement" submitted for the Degree of Doctor of Philosophy, is my original work and the dissertation has not formed the basis for the award of any degree, diploma, associateship or fellowship of similar other titles. It has not been submitted to any other University or Institution for the award of any degree or diploma.
      
      I further declare that all sources of information used in this thesis have been duly acknowledged and cited. The work presented herein is my own, and I take full responsibility for its authenticity and academic integrity.
      
      [Signature space]
      
      Place: Ahmedabad
      Date: March 2026
      
      (Nikita Pandit)

  Annexure_III:
    name: "Bonafide Certificate"
    content: |
      [Font: Times New Roman, 18pt, Bold, Centered]
      INDUS UNIVERSITY, AHMEDABAD-382115
      
      [Font: Times New Roman, 16pt, Bold, Centered]
      BONAFIDE CERTIFICATE
      
      [Font: Times New Roman, 14pt, Regular, Double spacing]
      Certified that this thesis titled "From Panchgavya to Pharmacology: Clinical Validation of Indigenous Cow Urine for Human Health Enhancement" is the bonafide work of Ms. NIKITA PANDIT who carried out the research under my supervision. Certified further, that to the best of my knowledge the work reported herein does not form part of any other thesis or dissertation on the basis of which a degree or award was conferred on an earlier occasion for this or any other candidate.
      
      [Signature space]
      
      Dr. Chetana Deoghare
      SUPERVISOR
      Department of Life Science (Clinical Research)
      IISHLS, Indus University, Ahmedabad-382115
      
      [Signature space]
      
      Dr. Yogranjan Jha
      CO-SUPERVISOR
      Department of Life Science (Clinical Research)
      IISHLS, Indus University, Ahmedabad-382115

  acknowledgement_template:
    content: |
      [Font: Times New Roman, 14pt, Bold, Centered]
      ACKNOWLEDGEMENT
      
      [Font: Times New Roman, 12pt, Double line spacing]
      First and foremost, I bow to the supreme divine, whose invisible grace has been the constant current beneath this long journey. Completing a doctoral thesis is not merely an intellectual exercise; it is a pilgrimage of patience, and I am profoundly grateful for the strength and well-being bestowed upon me.
      
      I owe an immeasurable debt of gratitude to my esteemed guide and mentor, Dr. Chetana Deoghare. Her faith in this topic, long before the data existed to support it, gave me the courage to begin. Her unwavering support, meticulous attention to detail, and her ability to see the larger story within the numbers have shaped not just this thesis, but my very identity as a researcher. I am also deeply thankful to my co-supervisor, Dr. Yogranjan Jha, whose expertise in clinical research provided the framework for our human observational study.
      
      My sincere thanks extend to Prof. (Dr.) Krishna Chandra Roy, Dean R&D and Dean IISHLS, at Indus University. His scholarly advice, constant encouragement, and administrative support have been the bedrock upon which this work was built.
      
      I cannot express enough gratitude to the participants of our study—the residents of Village Bhadoriya and Indore city. Without their trust, their willingness to share their health stories, and their patience with our countless questions, this work would have remained an abstract concept.
      
      I must also thank my family: my parents, whose sacrifices I can never fully repay, and my husband, who has been my anchor through every storm. To my friends and colleagues who offered a listening ear or a helping hand, thank you.
      
      Finally, I acknowledge the SHODH Fellowship from the Government of Gujarat, whose financial support allowed me to dedicate myself fully to this research.
      
      Place: Ahmedabad
      Date: March 2026
      
      [Signature space]
      
      Nikita Pandit

  abstract_template:
    content: |
      [Font: Times New Roman, 14pt, Bold, Centered]
      ABSTRACT
      
      [Font: Times New Roman, 12pt, Double line spacing]
      Indigenous cow urine (ICU), referred to as 'Gomutra' in classical Ayurvedic texts, has been used for centuries within the Panchgavya framework for its purported detoxifying, antimicrobial, and immunomodulatory properties. Despite a resurgence of interest in traditional medicine and a growing body of preclinical evidence, systematic clinical validation—particularly comparing its effects across different demographic settings—has remained conspicuously absent. This doctoral research was designed to bridge this translational chasm by adopting a four-tiered, integrative approach.
      
      The study commenced with a comprehensive biochemical characterization of ICU obtained from Bos indicus (Red Sindhi breed) across four distinct physiological states: adult, pregnant, lactating, and calf. Quantitative analysis revealed that the biochemical profile is highly dynamic, with pregnant and lactating samples exhibiting elevated levels of urea (up to 365.25 mg/dL), nitrogen, calcium (28.30 mg/dL), and sodium, while total phenolic content, a key indicator of antimicrobial potential, was highest in the adult raw sample (21.25 mg/dL).
      
      The second tier involved a multi-assay in-vitro evaluation of antioxidant capacity. ICU demonstrated potent, dose-dependent free radical scavenging activity against DPPH, superoxide anion, nitric oxide, and hydroxyl radicals, with the lactating raw sample (LRCU) showing the highest overall inhibition (81.54% for superoxide anion at 100 µL/mL).
      
      The third tier evaluated antimicrobial and cytoprotective efficacy. Raw adult urine (ARCU) demonstrated notable antibacterial activity against Proteus vulgaris and Bacillus subtilis, comparable to chloramphenicol, while showing no cytotoxicity towards human normal fibroblasts or HepG2 cells.
      
      The final and most significant tier was a comparative, cross-sectional human observational study conducted in Madhya Pradesh. A total of 240 participants were stratified into rural consumers (Village Bhadoriya), rural non-consumers, urban consumers (Indore city), and urban non-consumers. The results revealed striking positive associations between habitual ICU consumption and key immune parameters, including enhanced NK cell activity, improved CD4/CD8 ratio, and lower IL-6 levels.
      
      In conclusion, this research provides robust, multi-level evidence supporting the traditional use of indigenous cow urine, translating preliminary in-vitro observations into measurable positive clinical associations with human immune function and oxidative stress management.
      
      Keywords: Cow urine, Gomutra, Panchgavya, Antioxidant, Antimicrobial, Immunomodulatory, Clinical validation, Green chemistry, Red Sindhi

# =============================================================================
# GENERATION ORDER
# =============================================================================
generation_order:
  phase_1: "MAIN BODY CHAPTERS (Generate first in order)"
  chapter_order:
    - "Chapter_1_Introduction"
    - "Chapter_2_Literature_Review"
    - "Chapter_3_Materials_Methods"
    - "Chapter_4_Results_Discussion"
    - "Chapter_5_Overall_Discussion"
    - "Chapter_6_Conclusion"
  
  phase_2: "FRONT MATTER (Generate after chapters)"
  front_matter_order:
    - "Title_Page"
    - "Declaration"
    - "Plagiarism_Certificate"
    - "Bonafide_Certificate"
    - "Acknowledgement"
    - "Abstract"
    - "Table_of_Contents"
    - "List_of_Tables"
    - "List_of_Figures"
    - "List_of_Abbreviations"
  
  phase_3: "BACK MATTER (Generate after chapters)"
  back_matter_order:
    - "References"
    - "List_of_Publications"
    - "Vitae"
    - "Appendices"

# =============================================================================
# QUALITY ASSURANCE CHECKLIST
# =============================================================================
quality_assurance:
  pre_delivery_checks:
    - check: "page_count"
      target: "280-300 pages"
      action_if_fail: "Add or remove content"
    - check: "ai_content_percent"
      target: "<10%"
      action_if_fail: "Rewrite flagged sections"
    - check: "plagiarism_percent"
      target: "<10%"
      action_if_fail: "Rephrase cited content"
    - check: "citations_vs_references"
      target: "Every citation has reference"
      action_if_fail: "Add missing references"
    - check: "references_vs_citations"
      target: "Every reference cited at least once"
      action_if_fail: "Remove unused references"
    - check: "table_numbering"
      target: "Sequential per chapter"
      action_if_fail: "Renumber tables"
    - check: "figure_numbering"
      target: "Sequential per chapter"
      action_if_fail: "Renumber figures"
    - check: "equation_numbering"
      target: "(Chapter.Equation) format"
      action_if_fail: "Renumber equations"
    - check: "margin_left"
      target: "35-40mm"
      action_if_fail: "Adjust margins"
    - check: "margin_right"
      target: "20-25mm"
      action_if_fail: "Adjust margins"
    - check: "margin_top"
      target: "25-30mm"
      action_if_fail: "Adjust margins"
    - check: "margin_bottom"
      target: "25-30mm"
      action_if_fail: "Adjust margins"
    - check: "font_body"
      target: "Times New Roman, 12pt"
      action_if_fail: "Apply consistently"
    - check: "line_spacing_body"
      target: "1.5"
      action_if_fail: "Apply consistently"
    - check: "front_matter_numbering"
      target: "Roman numerals"
      action_if_fail: "Verify i, ii, iii..."
    - check: "main_body_numbering"
      target: "Arabic numerals"
      action_if_fail: "Verify 1, 2, 3..."

# =============================================================================
# DELIVERY FORMATS
# =============================================================================
delivery:
  formats:
    - type: "Microsoft Word"
      extension: ".docx"
      purpose: "Editable version"
    - type: "PDF/A"
      extension: ".pdf"
      purpose: "University submission"
    - type: "Cover Page"
      extension: ".pdf"
      purpose: "Separate file"
    - type: "Plagiarism Report"
      extension: ".pdf"
      purpose: "Turnitin simulation"
    - type: "AI Detection Report"
      extension: ".pdf"
      purpose: "GPTZero / Originality.ai"
  
  naming_convention:
    thesis_word: "Pandit_Nikita_PhD_Thesis_Final.docx"
    thesis_pdf: "Pandit_Nikita_PhD_Thesis_Final.pdf"
    cover_page: "Pandit_Nikita_Cover_Page.pdf"
    plagiarism_report: "Pandit_Nikita_Plagiarism_Report.pdf"
    ai_report: "Pandit_Nikita_AI_Report.pdf"

# =============================================================================
# EXECUTION INSTRUCTION
# =============================================================================
execute:
  instruction: |
    Load all source documents into the context.
    Then generate chapters in the following order:
    
    1. First, generate Chapter 1 (Introduction)
    2. Then Chapter 2 (Literature Review)
    3. Then Chapter 3 (Materials and Methods)
    4. Then Chapter 4 sections 4.1 through 4.5
    5. Then Chapter 5 (Overall Discussion)
    6. Then Chapter 6 (Conclusion)
    7. Then generate Front Matter
    8. Then generate Back Matter
    9. Finally, compile complete thesis and perform quality checks
    
    After each chapter, run AI detection and plagiarism checks.
    Rewrite any flagged content before proceeding to next chapter.
    
    The final output must be a complete 280-300 page thesis ready for submission.

# faq-item/* --- 8. FAQ Section (.section-faq) --- */

.section-faq {
    background-color: [#FAQ_BACKGROUND_COLOR]; /* Check Figma, often light gray or white */
    color: [#TEXT_COLOR_DARK]; 
    text-align: center;
    padding: [SECTION_PADDING]px 0; /* Adjust padding */
}

.section-faq h2 {
    font-size: [H2_FONT_SIZE]px;
    margin-bottom: 50px;
}

.faq-list {
    display: grid;
    /* Often a 2-column layout for FAQs */
    grid-template-columns: repeat(2, 1fr); 
    gap: 50px 80px; /* Vertical and horizontal space between columns/items */
    max-width: [MAX_WIDTH]px; /* Ensure layout is centered and contained */
    margin: 0 auto;
    text-align: left; /* Reset text alignment for Q/A content */
}

/* --- Individual FAQ Item Styling (.faq-item) --- */

.faq-item {
    /* Each question/answer block */
}

.faq-item h3 {
    /* Styling for the Question */
    font-size: [QUESTION_FONT_SIZE]px;
    font-weight: 700;
    margin-bottom: 10px;
}

.faq-item p {
    /* Styling for the Answer */
    font-size: [ANSWER_FONT_SIZE]px;
    line-height: 1.6;
    color: [#TEXT_COLOR_SECONDARY]; /* Lighter color for the answer text */
}

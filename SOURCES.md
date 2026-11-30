# Sources and field guide

## Auction records

1. [BCCI/IPL, auction announcement, 15 November 2024](https://www.iplt20.com/news/article/tata-ipl-2025-player-auction-list-announced). The initial announcement listed 574 candidates. The revised catalogue used here has 577 numbered entries.
2. [BCCI/IPL, TATA IPL 2025 Auction List with RTM, 19 November 2024](https://documents.iplt20.com/bcci/documents/1732248356511_TATA%20IPL%202025-%20Auction%20List%20with%20RTM%20-19.11.24.pdf). Convert numbered rows of the public PDF to a table. Retain identity, set, role, date of birth, country, experience fields and reserve. Batting/bowling style cells are outside this extract. Use the dated catalogue when a press account gives a different reserve. An auction set is a published group of players, often organised by role and marquee status.
3. [The Indian Express, sold-player table, updated 25 November 2024](https://indianexpress.com/article/sports/cricket/ipl-2025-auction-top-sold-unsold-players-full-list-live-streaming-updates-9687590/). Extract the five sale-table columns, skip subheaders and stop before unsold players. The raw file preserves spellings, units and RTM annotations. RTM denotes Right to Match. Buyer and actual RTM use never enter a model.
4. [India Today, franchise sale tables, 25 November 2024](https://www.indiatoday.in/sports/story/cricket-ipl-2025-auction-day-1-full-sold-players-unsold-purse-remaining-spots-left-2639432-2024-11-25). Extract names and winning bids, convert rupees to crore by dividing by 10,000,000 and reconcile each of the 182 individual prices.
5. [Mumbai Indians, day-two auction record](https://www.mumbaiindians.com/news/ipl-2025-mega-auction-the-live-blog-mumbai-indians-day-2). Lizaad Williams sold for INR 75 lakh. The original Indian Express line gives 30 lakh. The code makes one documented correction to the outcome.
6. [IPL, 2025 sold overview](https://www.iplt20.com/auction/2025/sold). The event narrative gives INR 639.15 crore, 182 signings and 62 overseas signings. Only auction signings enter this study.

## Historical performance

7. [IPL Stats, season-filtered 2024 batting and appearances](https://www.ipl-stats.com/season/2024/stats?tab=batting). Extract all 209 player rows and retain abbreviations, team and original numerical fields. Matches means appearances as counted in this season source. Some catalogue counts differ. Use one season source consistently. Runs are the 2024 season total, including genuine zero-run seasons.
8. [IPL T20 Stats, 2024 most wickets](https://iplt20stats.com/ipl-2024/stats/most-wickets). Extract its 123 displayed rows. The model uses membership of the group with at least ten wickets. Lower-coverage tail entries do not support precise wicket totals for every bowler. Cross-check leading performances against [Scroll’s contemporary report](https://scroll.in/field/1067876/data-check-at-ipl-2024-a-look-at-the-new-records-for-most-sixes-centuries-scored-and-more).
9. Link records by catalogue identity and season-specific aliases. Examples include RR Pant, Rasikh Salam, Arshad Khan and PVD Chameera. ID 220 identifies the bowler Akash Singh. ID 341 is a wicketkeeper with the same name. The shipped crosswalk records final links for all 182 names. Unlinked season-roster players receive zero recorded appearances and runs. Players outside the ten-wicket group receive a zero indicator. Incomplete third-party coverage or an identity error could attenuate the estimated form effect. A missing name in the low-wicket table is never interpreted as an exact wicket count.
10. Source CSVs are frozen factual extracts, not entire publisher webpages. Underlying official records and third-party tables are credited to their publishers. No open redistribution licence for the source webpages is asserted.

## Cleaned analytical table

| Field | Meaning |
|---|---|
| player, id | Observed sale-list spelling and revised auction catalogue identifier. Both excluded from models. |
| country, overseas | Catalogue country and indicator for a country other than India. Only the indicator is fitted. |
| set_no, log_set | Published set number and its natural logarithm. Only log_set is fitted. This is different from the eventual bidding sequence. |
| age, role, capped | Fractional age on 24 November 2024 from date of birth, catalogue specialism, and capped category as listed. The catalogue labels Pant as a batter. |
| reserve | Published pre-auction reserve, INR crore. 100 lakh = 1 crore. |
| matches24, runs24 | 2024 roster appearances and batting runs. Volume reflects opportunities as well as performance. |
| ten_wickets24 | 1 for at least ten 2024 IPL wickets, otherwise 0. |
| price | Realised winning bid, INR crore. Outcome only. |
| estimate, gap | In the valuations table, out-of-sample prediction and observed bid minus prediction, INR crore. |

## Academic references

- Rastogi, S. K., and Deodhar, S. Y. (2009). Player pricing and valuation of cricketing attributes: Exploring the IPL Twenty20 vision. *Vikalpa*. https://doi.org/10.1177/0256090920090202
- Karnik, A. (2010). Valuing cricketers using hedonic price models. *Journal of Sports Economics*. https://doi.org/10.1177/1527002509350442
- Karnik, A. (2013). Pricing of cricketers: The experience of two IPL auctions. *International Journal of Sport Finance*, 8(1). https://doi.org/10.1177/155862351300800101
- Malhotra, G. (2022). A comprehensive approach to predict auction prices and economic value creation of cricketers in the Indian Premier League (IPL). *Journal of Sports Analytics*, 8, 149–170. https://doi.org/10.3233/JSA-200580

## Software acknowledgments

Models, preprocessing, folds and scoring use scikit-learn. NumPy and SciPy supply numerical and statistical routines, pandas handles joins and tables, and Matplotlib and seaborn render the figures. Source-table reconciliation, benchmark design, feature groups and player scoring are documented in the notebook. Package versions used for execution appear in requirements.txt.

## Historical-only transfer experiment

- [Official BCCI/IPL catalogue for the 2022 auction, 1 February 2022](https://documents.iplt20.com/documents/IPL/document/2022/02/IPL2022PlayerAuction_List_Sets.pdf). Extract identifying columns, role, set, cap status and reserve for 590 listed players. Preserve the original catalogue spelling.
- [Salary Sport, historical 2022 sold-player table](https://salarysport.com/cricket/ipl/auction/2022/). Extract nationality, role, team, base and winning price. The archived 204 sale records total INR 551.70 crore, matching the [official 2022 event summary](https://www.iplt20.com/auction/2022/sold). Identity is joined via data/linkage_2022.csv. For example, R. Ashwin and Ravichandran Ashwin share catalogue ID 1.
- The 2022 franchise purse was [INR 90 crore](https://www.iplt20.com/news/article/vivo-ipl-2022-player-retention). The 2025 purse was [INR 120 crore](https://www.iplt20.com/news/article/ipl-governing-council-announces-tata-ipl-player-regulations-2025-27). For transfer only, express the new catalogue reserve in 2022-crore equivalents, predict from the 2022 fit and multiply the result by 120/90. The two purses were publicly known before the respective auctions.

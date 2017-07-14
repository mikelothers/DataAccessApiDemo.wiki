# Welcome to the DataAccessApiDemo wiki!

The DataAccessApiDemo demonstrates all the Data Access API calls. One requirement to use this app is a valid Paratext 8 username and registration code. It is written in [Electron](https://electron.atom.io/), a cross platform environment for apps written in JavaScript, HTML, and CSS. This demo will help make GET/POST API calls for Scripture and notes data to the Data Access server. Data obtained via this API, whether Scripture text or notes data, are in XML format. This demo also demonstrates other calls provided in the API.

## Installation in Windows
1. Download and install [NodeJs](https://nodejs.org/en/download)

2. Add the directory containing *npm* in your settings. On my system: _C:\Program Files\nodejs_


3. Install *electron* from a command shell (which is running as administrator):
   * _npm install electron --save-dev_

   For more details on installing electron see https://www.npmjs.com/package/electron.

4. Add the directory containing electron.exe to your path. On my system: _C:\Program Files\nodejs\node_modules\electron\dist_

5. Download and extract the ZIP file or clone the DataAccessApiDemo source code

6. Install dependencies: Open a command shell (running as administrator) and change to the directory containing the DataAccessApiDemo source files. Type:
   * _npm install --save-dev_

7. Run the DataAccessApiDemo app:
   * _npm start_

## Data Access API calls

When clicking on "Enter Paratext Registration", enter a valid Paratext 8 username and registration code. When the user clicks on "Submit", [a call to the Paratext registry server](https://data-access-dev.paratext.org/#authentication) will provide a JSON Web Token (JWT) that will provide authentication for subsequent API calls to the Data Access server. The JWT is valid for 20 minutes. It is possible to obtain a permanent token but that should only be used in secure environments.

As soon as the Paratext username and registration code is validated. A [projects](https://data-access-dev.paratext.org/#getProjects) API call provides a list of projects in which the current user is a member. Hovering over the name of each project in the list will display its project type, the Mercurial tip id of the project's repository on the Send/Receive server, and the project's id.

![tooltip when hovering over a Paratext project](https://lh3.googleusercontent.com/s8EOlZU5eZ_sNvVsgRYBvfnKthQJX3EbcbeiRL8Yp5X7CbpXQ7ELgsdwk-pDPozlTcCfGes_DrFpryeUoduNRTtgILKJykRQrk1lIsNJrvsox3siehZl_yZYli7n5qdJD0TIDgtRiDVhsBGJwAHwcReK7DZ_VQg3gYaq1a0yIySDGEFrIiXnUBmY7W6aO5g_8EteEMFo9f1JugzcadZmxHAJ1SkOFNsbYxfhbbzOiNZwhfKjxDckMCZdLstP_bCPe64ehf2z3OBBlFrt7MSRhEV9AXtt8x5L0wQ_jDRxzXItVD8wzE0xU4vR4JYkqKH12kZaS8LRxUYCjok2c_MSKePFs2cbmmHcjt1zeralCJynfhZBlFGfRwn95NhlznczX-g2LBgFgUlJ6VbM4z8soBVFyJCPivomncvwZLASML5Qg4UUkckfD-w8gd_Ta8sC-FLQ6M_9SDsjtEgcG9VL2N4qwiuECGoQ8My1m_qtHHoWPofBWPaFXyCvuhRPFo7xfzfe169j9TG_upaMuH1CI2wSmrXwufgiUBuwF6ne5kGRtlX_74glID0UxPcU4WGEHXnT4zhvv1g7-Zk6vPSrh6EJhSEp63_8uLmpf9OHTiiejMjvD-kMEJz3=w429-h139-no)

When the user clicks on a project, a [books](https://data-access-dev.paratext.org/#getBooks) API call provides a list of all the books that are available in the selected project.

![books included in selected project](https://lh3.googleusercontent.com/MiNfiNL9FxUG2nxA3t9j3FgpI3AAiY6e24P0PFxzReJf_N-mx1rQr6m82gymigjMNmd_MF5tpS0DOKxtEADNOq3BYT36dWp8oqRa5TpxacsWUgYvkAsT95sR8CbevUI8Vg3LYZf5vOk1Uhg2ZzgraI6S00FTzMLWpMuIgZAFultinF-HHcCLoy7900FgyW-wLI26CY4sqcylfQBFfPpiUm-vVWg2jnaLucDBsv84fiX4MnXSeQMuX-S1Ihp-8w_XAw2Pn8LdfNLtvSNy0RffNlE8A1cA6Z7GXpK8feBlgOD4jWO6vMTw-it4JyqTye7wfTwMNgsUvp9J2RyK_by5TngYNOUj6ZejTHq2URbKwiRDPBodI8FirwUdqcrYaOX85nWOuSzOFif4UpwIYT2EDWCbxo1qUqUzEsyq_cqUQGEXTdCrRft4uamkPK9P5AoprjoUFwWozDsvtG8hg1H3prjMieMbuZABfgLLEQ5wNokU1dpFVKaHWzhML63CDhhbdUJNqvSP6gvJU8WuoxJF-dbdUdHIu-3l-ffMPCAZhyqFKCMnlfDtwkOB6v-d2t0RSsuuKR0a0f0kX2g4foTvs-CjgDd8xrkK6kEWdRf4j130EM7l5JBB-uow=w535-h170-no)

When the user clicks on the *Request type* (either for Scripture text or notes), the top panel of the app will display a GET API call. 

![options for request type](https://lh3.googleusercontent.com/1J3XSL-0bWKatPxqcc3mbr-N8Nq7m1HyuFXLktiO7KX4DEZp3VGH1T9k5aENSvjYTkWDi1wadSyqU6iwepQBp9jgq5njsczBdk6HJyxpZeUyXPWHf7gk3U1SU3kWiAswsTxwRY8n3iB4V0OgjqqEOKJJNHq9jI9lsG5bZU3GNISa714rC5dnUAjfAKnenNrpM5t1p0fQpBG3fb6YdDlmPM69H7Un3k08W5M8G9FietJuzHamCVPskbOdi6hQR1anPPR8VRqw07ocEbVstpZiVWuTGstbEf1UboCGRGUbsjjRSKgDqepcjvwTPfb_PXj9-prCErEXLj_BtWHYODRyNEzYo6tvJNSgtr-ww3lNotYNIH9s8t-GzXTVWkmDECXz6x6uH4QIP_X8fJGGusEKKE9WjBBE4C0ztaWPyAX2e1tOjFEHPUlWtUiiCadn6mrsDcMVHD7_mCox-WMY1ShvB1i-frYpv6E-tsDnQ4QOZj6R-p2zeCxctuErzrl0I1J2aBEn_LD49YNehCr9q7zbiyIcBKxjSc4-BWryo2aW_REQ413XvCpzYiM03wLQx_yz5qtpZbkxdvHJaGW87zBhG1-x5di4VgvJs_7NfJvrlgw3A2_GvfoUyImg=w550-h44-no)

![top panel with API call](https://lh3.googleusercontent.com/CPOsOV3X2pQyC0FOYYmR8n-mBQERRBGq-oNvjmpRPxvGz20pWww9qEowk1evy84d_Qdf2gitkVF9qTLLQZNTKxNt5u55m1WkIzt9CVt00D3VdWMkEhfxsnng5GNAFYDJ2Jl_HJY7NQ1CHSpJkoDiIysopf0IMFYh3wJ-exE4IXK89wGZgFKKGM5OnMYBTEwBbOo6IwhU76hswvz1lzoGdwhLz-ceScDsOtkeW1A8N6gT7ju3-G2bMEq--QVHuc9Ly0HJIlOKAAn34XsbVX033d4PqLTn2kf_KS7Y9N_WU6GOlZfenSgyLWRap5LywQ9-UNSWVb-CvdcHHTPtfRtiPUG-LXqY0nhjmN-IYyCwPwcx-RM9820UoljHuHsuIUnDlbYx5FJZwemGhmgKRwPOfVPLLuxE7IilCERlHehAEKPa9KdbS13x5BCCJEo_Q4aCcdMq0979SL1u-tDWEHG4Zvz000SitUL3sI84PlolhFPK9tfTEX1BETB-WOXDSiYuY1I5SO8N3K91PHWcCt1nb-ulWW-Z2qZ1zoVlntWiqL2nC0SYbCMwuIeQ2MnbMu4PW6T2YW3TrZLYLdeHFml3EtXj8osmluh2THWWvGIgsxoTWRHqBxHi4xlS=w764-h179-no)

[Scripture text GET requests](https://data-access-dev.paratext.org/#getText) may (optionally) specify a chapter.

![Scripture options](https://lh3.googleusercontent.com/XLMuhMllFuh0uanwSJVGVznJUqwApyN9mW68-9UOCFt7XdtAm4_ebde6jYAKQnSufYUaDguHaYj0uHIrGM2nJ8mqUp-mpmwEGT9mjet66cU1OyyCZiPK63XpqhUJqmwtTbw1_pCQyJd0gyIQja6rc8RlERrql5T9MrnYpVO7_HlQ14u4mtgmHtvciCRbkNtoc7ewBh3Gt7rrAv8V8jTy77Y3QVOOL4-oolQfvr-5meYIHCGhLrDS29ygu2ENCi5crqzjw3ffflPB5e5oPK3V_CyAOFoiHu8s5tFB-GSA2FCdiQnGkTu8ZQpgFn3l6E9jiJ2aOycXc5B4FPFlyG2L91TbudDmJois3lzAoTREWQh4rPaOgQwM4gqjrla3s4kc2_sp8DAbd55o1-NSjmUTtqqga3nt-zl-CkTTIn4s8poiBe8PuGCIw3h7cVug8u4YCtXzZQhdW1Gd2WgCPYDRekzjQVkPIhEJh56OjSzNpSY3irJ2g4TXRuJcf8RBxrgebKNbe8v_RwtNwSi77wYrF5lOTLqy6E3OVw_EIYVbtJOtwdNDEieMUZ11wtC13MDF8GQ4VrXMsv7ymbJyLsF7G3c3zgZohDXxN4lRoxJnROYIAf6ls2W6MLin=w550-h145-no)

[Notes GET requests](https://data-access-dev.paratext.org/#getNotes) may (optionally) specify whether to get:
* only unresolved notes, 
* only notes within a chapter/verse range, and/or 
* only notes created on or after a specified date.

![options to get notes](https://lh3.googleusercontent.com/Wy27Lgr6BmR58sDeJ3LtOfHnjS5_IG9wLMmrc_dIjj0Rb1k4kmUoHmR0WjGeooj33zwU-uA87NdJgYFWMewvs2AlzAOldK2SARTNtnGdy1Xe3OYgReuLkqNXcCe2pB6TCjGeercAdskuEQBuemZjUt6assYeUlgvUerlr24Wa6glpLiNb7wGodDGGuWzQy6jYJCWvVnKViUz1HFCq6hiDf-PGtqWyuRJGmnhSQy0b6cQsoz4081AViLA16VCNxUGjkqyC7xJ0tJjxpPqLB5TiDF2G3JOgct7xlg-QlYRNcZz-Jc0qVAWsutnrUqwwnDqOqHcNAAGmN-lHK2vcDd9BP_meyh3thV1eCEZ8vKZpr2lM869snqIatipAnlE9CRNL2OGtZYgY7fqlyzZusl1iYwJeciy2DhDs1cwauH-EvhjEYAPgmiWk97om4C_SJrP0l2LzHOw3mODHR0MbWJEig7DXExIdkN3g2e1D8iq18_JPU4d_tCShVttR3YL6aKVWoTLwtLSR2CplQZYk9pYOc_U4f7LP_BYJO19Cy31eRS9MTJ3tozkz4T4-fMlwlI1k-cKw_EVkoCzba6BCIRxxR-r2u2fpIFYpNmg_nuyFkmvRkJvp8tZUYp5=w545-h343-no)

After options for either Scripture or notes are selected, the user may click on *Get Data* in the top panel of the app to make a [get text](https://data-access-dev.paratext.org/#getText) or [get notes](https://data-access-dev.paratext.org/#getNotes) API call. If the call is successful, the XML format of the requested data will be displayed in the right-hand column of the app. If there is a problem with the GET API call, an error dialog will appear.

If the user requested Scripture text, the *Check Revisions* button will appear in the top panel. A click on this button will make a [revisions](https://data-access-dev.paratext.org/#getRevisions) API call to get the Mercurial revision of each chapter in the book. A dialog will appear displaying whether one or more chapters in the book have been modified (or deleted) on the Send/Receive server since the Scripture book text was obtained with the GET API call.

![revisions changed on Send/Receive server](https://lh3.googleusercontent.com/tPVR9GveI0MZdnN1THUfo72kpXvDLPQruhyFrIg0K6MSSX39LijoCq7xz179j1yicTVp3HiYlkm1FaamnuUv9nMNw3b0BGsGXCPqq9xYAhGUuHbLf16n8Y0pMTATK3BLywkLjhfEi_07UNM5Uyz6NmvT4Bsd7BpeJTU1o2EmU5roZ1B0BNk9H2v0acDLUiC81vDJfd1C5w1LEa9DzKfvC-hiGBFsT9Hw2xuXDHTTqs5Q-O5LX_Bw7bIXa4DHLOWYm8ZKsCMpzre1as2IstVNrK6-jNk44QLdatcgnpXE01XuA9FFn3Lo6pdiBDD2X5RGBKWlrVovGz64kkw2BzD13vZAGarW4U4dWfIwtlWnjqWekc6Ya7oKoV-M5Hmy8_QTauKUlG1lwydA4MRI2nd0bgH28sjHdMREBHuTFzbZjpi1GM_1d_dbKHr3alkdLOr6tHo82Bi0SK5qCHSPj-pDGnuSqEsUHgaCGZpudJfHKWD7g3tN0W4CxHHI8AMIGet7g0Y1IstjbRc2HPjH3MFHQLRCveUsXZRoCEoezeTmMy7ujuSo3pwwT4CThRIpFt77ESWVCN4Xi5OcGimwA-ayKvajp5uG66_D1AGjV5FtAFdAUAztjI2YqMCK=w608-h401-no)

Any modification of the XML displayed in the app will cause the *Save Data* button to appear. Hovering over this button will display the post command in a tooltip:
* a [POST text](https://data-access-dev.paratext.org/#postText) API call will be made for Scripture data or
* a [POST notes](https://data-access-dev.paratext.org/#postNotes) API call will be made for notes data.

Click the *Save Data* button to make the POST API call. If the POST completes successfully, a dialog will appear notifying the user of the new Mercurial tip id of the Paratext project. 

![successful post notification](https://lh3.googleusercontent.com/ngH1T_MI896flGr8Q0Jd3r-KcSAnHy1jxgpIxTLJqrgNbXp9EZ_oDIRwF2LJ9laewPKFTw1j3EU74DVmwFVMAYkkKX8mJHenon5eEK6d9_v9CXSHocKkRwvKA35DBOjIZ4Racqn_WLDxZTAe0C11ZITQzZHcLT-shB-ruG1r-z-97xdJ9GFKHvgrbbUqNXCsI3eImBIlGksMpYzngu_HBxVNLrD2fZFgzkCX1MASaP3ES-vwkVssksNL8kqU3sbho9t6VLDV4jlVijLVMhaK-XhNwyru9OIplNpjq2mU3U7pVrSeAxZd7AsihdpXc1pwSQlt8MN20SaWtjK7mVXnXehTyKCk1MRGGLM2J2gX_YX_jPQiuTCArq7rut8FqFXO0PdlRuFlR0g0g57jPXRhx9QnzewRsdwSLtmQJ9e3OuNWTWQ-r_0LMLnbb2S4UwCDXA-da2jnUTP5rXrSNiD2go29MjQEc9k3FLqe-8RomOfKyuh7ZC4T0j2nk7G7-E4A34MvSD2AmsM1b_nfC518aYmMPF5ch8wz0oemVCXsjqbKTzQ73dXgNQfXYq3faDa01er8Ah1622ciNe4aEBc_psKoIGVANNBUOHzjbVtG6cSReG9DgDIn8tq0=w607-h221-no)

Otherwise, a dialog with an error message will appear. One possible error is that the currently-authenticated user may not have permission to POST the specified Scripture text.

![post failure notification](https://lh3.googleusercontent.com/ibOWpIDjKvs3GZjoUIr6et-NbhXS4M7DjPfP1IfaYWPdfyXJD50H0DktpCSYWlVy5uH7Msu3ya_G0iphSGBIsSPjCwJnFOqHjfmBa9gHAyJQfe2_m5fg8IOICPuaujDWMgbzqV67TI46erVUjXxtjDQzYREG2nT41a0ZbgtUxkRWWeJswRlWYxZpCGzQt0Phu14sRr8MH5SJXXodiQPEcSjGD-ThHExMXnWcaQxdGqX_fu5R03gpOq3t3Rz6412gXCSBvsOJ5qv92SljCQgywoYE7xESB1RiPdWFc2BTYu8DU1PYhyidnop8keZyY7M-Fn6Bn6rS1aM14Azd1KVs9Y41FxEaCJFMGq5ag-qrLqKZ1Iowbn52KOYmAIest6aJIXSkpkVCEWb2JKTsa60eU9c8qrr1z9tHuGmq86ZjKAu6lZujeKiy-Z2qaK8_YtGvXyuT3swXhmBOtv2iGutQWDbq79CDN2putaZx9ilM_P8Jp9UWKLCUJQ_t__860HTMpVmabQp8JFoQ6QGkM6z4xOK48YAl4hV6vecsIP9O77Y2Px3YTX46iK_NDzPL3zEmQr0-iVD96PqvtAw_EbVnIKr6Uqsfrwf6kNgKq4e_ucY4FpAOhGLQcpFT=w610-h228-no)
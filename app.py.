import streamlit as st
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt

# ==================================================
# 1. WEBSITE CONFIGURATION
# ==================================================

st.set_page_config(
    page_title="PET Recycling Simulator",
    page_icon="♻️",
    layout="wide"
)

st.markdown("""
<style>
    .main {
        background-color: #F7FAF8;
    }
    .stMetric {
        background-color: white;
        padding: 15px;
        border-radius: 10px;
        border: 1px solid #DDE8E0;
    }
    h1, h2, h3 {
        color: #176B45;
    }
</style>
""", unsafe_allow_html=True)


# ==================================================
# 2. SIMULATION FUNCTION
# ==================================================

def simulate_pet(
    feed_mass,
    contamination,
    washing_efficiency,
    washing_loss,
    processing_loss,
    washing_cost_rate,
    processing_cost_rate
):

    # Initial material calculation
    initial_pet = feed_mass * (1 - contamination)
    initial_contaminants = feed_mass * contamination

    # Washing stage
    contaminants_removed = (
        initial_contaminants * washing_efficiency
    )

    remaining_contaminants = (
        initial_contaminants - contaminants_removed
    )

    pet_after_washing = (
        initial_pet * (1 - washing_loss)
    )

    washing_pet_loss = (
        initial_pet - pet_after_washing
    )

    # Mechanical processing stage
    final_pet = (
        pet_after_washing * (1 - processing_loss)
    )

    processing_pet_loss = (
        pet_after_washing - final_pet
    )

    total_pet_loss = (
        washing_pet_loss + processing_pet_loss
    )

    # Recovery efficiency
    recovery_efficiency = (
        final_pet / initial_pet * 100
        if initial_pet > 0 else 0
    )

    # Cost estimation
    washing_cost = (
        initial_pet * washing_cost_rate
    )

    processing_cost = (
        pet_after_washing * processing_cost_rate
    )

    total_cost = washing_cost + processing_cost

    cost_per_kg = (
        total_cost / final_pet
        if final_pet > 0 else 0
    )

    # Mass balance validation
    total_output = (
        final_pet
        + total_pet_loss
        + contaminants_removed
        + remaining_contaminants
    )

    mass_balance_difference = feed_mass - total_output

    return {
        "Initial Feed (kg)": feed_mass,
        "Initial PET (kg)": initial_pet,
        "Initial Contaminants (kg)": initial_contaminants,
        "Contaminants Removed (kg)": contaminants_removed,
        "Remaining Contaminants (kg)": remaining_contaminants,
        "PET After Washing (kg)": pet_after_washing,
        "Washing PET Loss (kg)": washing_pet_loss,
        "Processing PET Loss (kg)": processing_pet_loss,
        "Final Recovered PET (kg)": final_pet,
        "Total PET Loss (kg)": total_pet_loss,
        "Recovery Efficiency (%)": recovery_efficiency,
        "Washing Cost (RM)": washing_cost,
        "Processing Cost (RM)": processing_cost,
        "Total Cost (RM)": total_cost,
        "Cost per kg Recovered PET (RM/kg)": cost_per_kg,
        "Mass Balance Difference (kg)": mass_balance_difference
    }


# ==================================================
# 3. DEFAULT PARAMETERS
# ==================================================

DEFAULT_FEED = 100.0
DEFAULT_CONTAMINATION = 0.05
DEFAULT_WASHING_EFFICIENCY = 0.90
DEFAULT_WASHING_LOSS = 0.02
DEFAULT_PROCESSING_LOSS = 0.03

DEFAULT_WASHING_COST = 0.20
DEFAULT_PROCESSING_COST = 0.35


# ==================================================
# 4. SIDEBAR NAVIGATION
# ==================================================

st.sidebar.title("♻️ PET Recycling")
st.sidebar.caption("Simulation and Optimization System")

page = st.sidebar.radio(
    "Navigation",
    [
        "Home",
        "PET Simulation",
        "Scenario Analysis",
        "Sensitivity Analysis",
        "Cost Analysis",
        "Optimization",
        "Mass Balance Validation"
    ]
)

st.sidebar.divider()

st.sidebar.info(
    "This website uses a Python-based simulation "
    "to study PET material recovery during washing "
    "and mechanical processing."
)


# ==================================================
# 5. HOME PAGE
# ==================================================

if page == "Home":

    st.title("♻️ PET Recycling Simulator")

    st.subheader(
        "Python-Based Simulation and Optimization "
        "for Sustainable Materials Recovery"
    )

    st.write("""
    Welcome to the PET Recycling Simulator.

    This system evaluates the material recovery efficiency
    of pre-sorted PET plastic waste through two main stages:

    **1. Washing Stage**
    - Removes remaining contaminants.
    - Estimates PET material loss during washing.

    **2. Mechanical Processing Stage**
    - Estimates PET material loss during mechanical processing.
    - Calculates the final recovered PET mass.

    The simulation also evaluates estimated processing costs
    and compares different operating scenarios.
    """)

    st.divider()

    col1, col2, col3 = st.columns(3)

    col1.metric("Main Material", "PET")
    col2.metric("Included Stages", "2")
    col3.metric("Simulation Method", "Python")

    st.subheader("Project Scope")

    st.markdown("""
    - Input: Pre-sorted PET waste.
    - Washing: Included.
    - Mechanical processing: Included.
    - Sorting: Excluded.
    - Drying: Excluded.
    - Method: Python-based simulation.
    - Data: Secondary data and clearly stated assumptions.
    """)

    st.warning(
        "The default parameter values are illustrative "
        "assumptions for simulation purposes. They are not "
        "confirmed industrial operating data."
    )


# ==================================================
# 6. PET SIMULATION PAGE
# ==================================================

elif page == "PET Simulation":

    st.title("PET Recycling Simulation")

    st.write(
        "Enter the operating parameters to estimate "
        "PET recovery after washing and mechanical processing."
    )

    st.subheader("Input Parameters")

    col1, col2 = st.columns(2)

    with col1:

        feed_mass = st.number_input(
            "Initial pre-sorted PET feed mass (kg)",
            min_value=0.1,
            value=DEFAULT_FEED,
            step=10.0
        )

        contamination_percent = st.slider(
            "Residual contamination (%)",
            min_value=0.0,
            max_value=30.0,
            value=5.0,
            step=1.0
        )

        washing_efficiency_percent = st.slider(
            "Washing efficiency (%)",
            min_value=0.0,
            max_value=100.0,
            value=90.0,
            step=1.0
        )

    with col2:

        washing_loss_percent = st.slider(
            "PET washing loss (%)",
            min_value=0.0,
            max_value=50.0,
            value=2.0,
            step=1.0
        )

        processing_loss_percent = st.slider(
            "Mechanical processing loss (%)",
            min_value=0.0,
            max_value=50.0,
            value=3.0,
            step=1.0
        )

    st.subheader("Estimated Processing Cost")

    col3, col4 = st.columns(2)

    with col3:

        washing_cost_rate = st.number_input(
            "Washing cost (RM/kg PET input)",
            min_value=0.0,
            value=DEFAULT_WASHING_COST,
            step=0.05
        )

    with col4:

        processing_cost_rate = st.number_input(
            "Mechanical processing cost (RM/kg)",
            min_value=0.0,
            value=DEFAULT_PROCESSING_COST,
            step=0.05
        )

    if st.button("Run PET Simulation", type="primary"):

        result = simulate_pet(
            feed_mass,
            contamination_percent / 100,
            washing_efficiency_percent / 100,
            washing_loss_percent / 100,
            processing_loss_percent / 100,
            washing_cost_rate,
            processing_cost_rate
        )

        st.divider()
        st.subheader("Simulation Results")

        col1, col2, col3 = st.columns(3)

        col1.metric(
            "Recovered PET",
            f"{result['Final Recovered PET (kg)']:.2f} kg"
        )

        col2.metric(
            "Recovery Efficiency",
            f"{result['Recovery Efficiency (%)']:.2f}%"
        )

        col3.metric(
            "Total PET Loss",
            f"{result['Total PET Loss (kg)']:.2f} kg"
        )

        st.subheader("Detailed Results")

        result_df = pd.DataFrame(
            list(result.items()),
            columns=["Parameter", "Result"]
        )

        st.dataframe(
            result_df,
            use_container_width=True,
            hide_index=True
        )

        st.download_button(
            "Download Simulation Results (CSV)",
            result_df.to_csv(index=False).encode("utf-8"),
            file_name="pet_simulation_results.csv",
            mime="text/csv"
        )

        st.subheader("PET Material Distribution")

        labels = [
            "Final Recovered PET",
            "PET Material Loss",
            "Contaminants Removed",
            "Remaining Contaminants"
        ]

        values = [
            result["Final Recovered PET (kg)"],
            result["Total PET Loss (kg)"],
            result["Contaminants Removed (kg)"],
            result["Remaining Contaminants (kg)"]
        ]

        fig, ax = plt.subplots()

        ax.pie(
            values,
            labels=labels,
            autopct="%1.1f%%",
            startangle=90
        )

        ax.set_title("Material Distribution")

        st.pyplot(fig)
        plt.close(fig)


# ==================================================
# 7. SCENARIO ANALYSIS PAGE
# ==================================================

elif page == "Scenario Analysis":

    st.title("Scenario Analysis")

    st.write("""
    This section compares different combinations of
    PET washing loss and mechanical processing loss.
    """)

    feed_mass = DEFAULT_FEED
    contamination = DEFAULT_CONTAMINATION
    washing_efficiency = DEFAULT_WASHING_EFFICIENCY

    washing_cost_rate = DEFAULT_WASHING_COST
    processing_cost_rate = DEFAULT_PROCESSING_COST

    washing_losses = [1, 2, 3, 5]
    processing_losses = [2, 3, 5, 8]

    scenario_results = []

    scenario_number = 1

    for wl in washing_losses:

        for pl in processing_losses:

            result = simulate_pet(
                feed_mass,
                contamination,
                washing_efficiency,
                wl / 100,
                pl / 100,
                washing_cost_rate,
                processing_cost_rate
            )

            scenario_results.append({
                "Scenario": scenario_number,
                "Washing Loss (%)": wl,
                "Processing Loss (%)": pl,
                "Recovered PET (kg)": result[
                    "Final Recovered PET (kg)"
                ],
                "Recovery Efficiency (%)": result[
                    "Recovery Efficiency (%)"
                ],
                "Total PET Loss (kg)": result[
                    "Total PET Loss (kg)"
                ],
                "Total Cost (RM)": result[
                    "Total Cost (RM)"
                ],
                "Cost per kg (RM/kg)": result[
                    "Cost per kg Recovered PET (RM/kg)"
                ]
            })

            scenario_number += 1

    df = pd.DataFrame(scenario_results)

    st.subheader("Comparison of 16 Scenarios")

    st.dataframe(
        df.round(3),
        use_container_width=True,
        hide_index=True
    )

    st.download_button(
        "Download Scenario Results",
        df.to_csv(index=False).encode("utf-8"),
        file_name="pet_scenario_analysis.csv",
        mime="text/csv"
    )

    st.subheader("Recovery Efficiency Comparison")

    fig, ax = plt.subplots(figsize=(10, 5))

    ax.bar(
        df["Scenario"].astype(str),
        df["Recovery Efficiency (%)"]
    )

    ax.set_xlabel("Scenario")
    ax.set_ylabel("Recovery Efficiency (%)")
    ax.set_title("PET Recovery Efficiency for 16 Scenarios")

    st.pyplot(fig)
    plt.close(fig)


# ==================================================
# 8. SENSITIVITY ANALYSIS PAGE
# ==================================================

elif page == "Sensitivity Analysis":

    st.title("Sensitivity Analysis")

    st.write("""
    Sensitivity analysis investigates how changes in
    PET washing loss and mechanical processing loss
    affect the final recovered PET mass.
    """)

    feed_mass = DEFAULT_FEED
    contamination = DEFAULT_CONTAMINATION
    washing_efficiency = DEFAULT_WASHING_EFFICIENCY

    washing_cost_rate = DEFAULT_WASHING_COST
    processing_cost_rate = DEFAULT_PROCESSING_COST

    loss_values = [0, 1, 2, 3, 4, 5, 6, 7, 8, 10]

    washing_results = []
    processing_results = []

    for loss in loss_values:

        result = simulate_pet(
            feed_mass,
            contamination,
            washing_efficiency,
            loss / 100,
            0.02,
            washing_cost_rate,
            processing_cost_rate
        )

        washing_results.append({
            "Washing Loss (%)": loss,
            "Recovered PET (kg)": result[
                "Final Recovered PET (kg)"
            ],
            "Recovery Efficiency (%)": result[
                "Recovery Efficiency (%)"
            ]
        })

        result = simulate_pet(
            feed_mass,
            contamination,
            washing_efficiency,
            0.02,
            loss / 100,
            washing_cost_rate,
            processing_cost_rate
        )

        processing_results.append({
            "Processing Loss (%)": loss,
            "Recovered PET (kg)": result[
                "Final Recovered PET (kg)"
            ],
            "Recovery Efficiency (%)": result[
                "Recovery Efficiency (%)"
            ]
        })

    wash_df = pd.DataFrame(washing_results)
    process_df = pd.DataFrame(processing_results)

    st.subheader("Effect of Washing Loss")

    st.dataframe(
        wash_df.round(3),
        use_container_width=True,
        hide_index=True
    )

    fig, ax = plt.subplots()

    ax.plot(
        wash_df["Washing Loss (%)"],
        wash_df["Recovered PET (kg)"],
        marker="o"
    )

    ax.set_xlabel("Washing PET Loss (%)")
    ax.set_ylabel("Recovered PET (kg)")
    ax.set_title("Effect of Washing Loss on PET Recovery")

    st.pyplot(fig)
    plt.close(fig)

    st.subheader("Effect of Mechanical Processing Loss")

    st.dataframe(
        process_df.round(3),
        use_container_width=True,
        hide_index=True
    )

    fig, ax = plt.subplots()

    ax.plot(
        process_df["Processing Loss (%)"],
        process_df["Recovered PET (kg)"],
        marker="o"
    )

    ax.set_xlabel("Mechanical Processing Loss (%)")
    ax.set_ylabel("Recovered PET (kg)")
    ax.set_title("Effect of Processing Loss on PET Recovery")

    st.pyplot(fig)
    plt.close(fig)


# ==================================================
# 9. COST ANALYSIS PAGE
# ==================================================

elif page == "Cost Analysis":

    st.title("Estimated Processing Cost Analysis")

    st.write("""
    This section estimates washing and mechanical
    processing costs based on the assumed cost rates.
    """)

    feed_mass = st.number_input(
        "Feed mass (kg)",
        min_value=0.1,
        value=100.0,
        step=10.0
    )

    washing_rate = st.number_input(
        "Washing cost (RM/kg PET input)",
        min_value=0.0,
        value=0.20,
        step=0.05
    )

    processing_rate = st.number_input(
        "Processing cost (RM/kg)",
        min_value=0.0,
        value=0.35,
        step=0.05
    )

    result = simulate_pet(
        feed_mass,
        DEFAULT_CONTAMINATION,
        DEFAULT_WASHING_EFFICIENCY,
        DEFAULT_WASHING_LOSS,
        DEFAULT_PROCESSING_LOSS,
        washing_rate,
        processing_rate
    )

    col1, col2, col3 = st.columns(3)

    col1.metric(
        "Washing Cost",
        f"RM {result['Washing Cost (RM)']:.2f}"
    )

    col2.metric(
        "Processing Cost",
        f"RM {result['Processing Cost (RM)']:.2f}"
    )

    col3.metric(
        "Total Cost",
        f"RM {result['Total Cost (RM)']:.2f}"
    )

    st.metric(
        "Cost per kg Recovered PET",
        f"RM {result['Cost per kg Recovered PET (RM/kg)']:.3f}"
    )

    cost_df = pd.DataFrame({
        "Process": ["Washing", "Mechanical Processing"],
        "Cost (RM)": [
            result["Washing Cost (RM)"],
            result["Processing Cost (RM)"]
        ]
    })

    st.subheader("Cost Distribution")

    fig, ax = plt.subplots()

    ax.bar(
        cost_df["Process"],
        cost_df["Cost (RM)"]
    )

    ax.set_ylabel("Estimated Cost (RM)")
    ax.set_title("Estimated PET Recycling Processing Cost")

    st.pyplot(fig)
    plt.close(fig)

    st.dataframe(
        cost_df,
        use_container_width=True,
        hide_index=True
    )

    st.warning(
        "These are simplified estimated processing costs. "
        "They do not represent verified industrial costs "
        "and exclude other expenses such as labour, energy, "
        "water, chemicals, equipment and wastewater treatment."
    )


# ==================================================
# 10. OPTIMIZATION PAGE
# ==================================================

elif page == "Optimization":

    st.title("PET Recycling Optimization")

    st.write("""
    This section ranks the 16 operating scenarios
    based on recovery efficiency and estimated cost
    per kilogram of recovered PET.
    """)

    washing_losses = [1, 2, 3, 5]
    processing_losses = [2, 3, 5, 8]

    results = []

    for wl in washing_losses:

        for pl in processing_losses:

            result = simulate_pet(
                DEFAULT_FEED,
                DEFAULT_CONTAMINATION,
                DEFAULT_WASHING_EFFICIENCY,
                wl / 100,
                pl / 100,
                DEFAULT_WASHING_COST,
                DEFAULT_PROCESSING_COST
            )

            results.append({
                "Washing Loss (%)": wl,
                "Processing Loss (%)": pl,
                "Recovered PET (kg)": result[
                    "Final Recovered PET (kg)"
                ],
                "Recovery Efficiency (%)": result[
                    "Recovery Efficiency (%)"
                ],
                "Cost per kg (RM/kg)": result[
                    "Cost per kg Recovered PET (RM/kg)"
                ]
            })

    df = pd.DataFrame(results)

    # Rank highest recovery first
    df["Recovery Rank"] = (
        df["Recovery Efficiency (%)"]
        .rank(ascending=False, method="min")
    )

    # Rank lowest cost first
    df["Cost Rank"] = (
        df["Cost per kg (RM/kg)"]
        .rank(ascending=True, method="min")
    )

    # Equal-weight ranking
    df["Combined Rank Score"] = (
        df["Recovery Rank"] + df["Cost Rank"]
    )

    df = df.sort_values(
        by=[
            "Combined Rank Score",
            "Recovery Efficiency (%)"
        ],
        ascending=[True, False]
    ).reset_index(drop=True)

    df.index = df.index + 1
    df.index.name = "Overall Rank"

    st.subheader("Optimization Ranking")

    st.dataframe(
        df.round(3),
        use_container_width=True
    )

    best = df.iloc[0]

    st.success("Best-ranked scenario based on the selected ranking method")

    col1, col2, col3 = st.columns(3)

    col1.metric(
        "Recovered PET",
        f"{best['Recovered PET (kg)']:.2f} kg"
    )

    col2.metric(
        "Recovery Efficiency",
        f"{best['Recovery Efficiency (%)']:.2f}%"
    )

    col3.metric(
        "Cost per kg",
        f"RM {best['Cost per kg (RM/kg)']:.3f}"
    )

    st.info(
        "The combined ranking gives equal importance to "
        "recovery efficiency and cost per kilogram. "
        "It is a simplified decision-making method, "
        "not a universal industrial optimum."
    )

    st.download_button(
        "Download Optimization Results",
        df.to_csv().encode("utf-8"),
        file_name="pet_optimization_results.csv",
        mime="text/csv"
    )


# ==================================================
# 11. MASS BALANCE VALIDATION PAGE
# ==================================================

elif page == "Mass Balance Validation":

    st.title("Mass Balance Validation")

    st.write("""
    Mass balance validation checks whether the initial
    feed mass is accounted for by the final recovered PET,
    PET material losses, removed contaminants and
    remaining contaminants.
    """)

    result = simulate_pet(
        DEFAULT_FEED,
        DEFAULT_CONTAMINATION,
        DEFAULT_WASHING_EFFICIENCY,
        DEFAULT_WASHING_LOSS,
        DEFAULT_PROCESSING_LOSS,
        DEFAULT_WASHING_COST,
        DEFAULT_PROCESSING_COST
    )

    input_mass = result["Initial Feed (kg)"]

    output_mass = (
        result["Final Recovered PET (kg)"]
        + result["Total PET Loss (kg)"]
        + result["Contaminants Removed (kg)"]
        + result["Remaining Contaminants (kg)"]
    )

    difference = input_mass - output_mass

    tolerance = 1e-6

    st.subheader("Mass Balance Equation")

    st.latex(
        r"Input\ Mass = Total\ Output\ Mass"
    )

    st.write(
        "**Total Output Mass = Final PET + PET Loss "
        "+ Removed Contaminants + Remaining Contaminants**"
    )

    col1, col2, col3 = st.columns(3)

    col1.metric(
        "Input Mass",
        f"{input_mass:.3f} kg"
    )

    col2.metric(
        "Output Mass",
        f"{output_mass:.3f} kg"
    )

    col3.metric(
        "Difference",
        f"{difference:.8f} kg"
    )

    st.subheader("Validation Result")

    if abs(difference) < tolerance:

        st.success(
            "PASS: The mass balance is mathematically consistent."
        )

    else:

        st.error(
            "FAIL: The input and output masses do not balance."
        )

    validation_df = pd.DataFrame({
        "Mass Balance Component": [
            "Initial Feed",
            "Final Recovered PET",
            "Total PET Loss",
            "Contaminants Removed",
            "Remaining Contaminants",
            "Total Output Mass"
        ],
        "Mass (kg)": [
            input_mass,
            result["Final Recovered PET (kg)"],
            result["Total PET Loss (kg)"],
            result["Contaminants Removed (kg)"],
            result["Remaining Contaminants (kg)"],
            output_mass
        ]
    })

    st.dataframe(
        validation_df.round(5),
        use_container_width=True,
        hide_index=True
    )

    st.caption(
        "Note: Mass balance validation confirms mathematical "
        "consistency only. It does not independently validate "
        "the model against experimental or industrial data."
    )


# ==================================================
# 12. FOOTER
# ==================================================

st.divider()

st.caption(
    "PET Recycling Simulator | Python-Based Simulation "
    "and Optimization | Capstone Project"
)

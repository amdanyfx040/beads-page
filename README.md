# beads-page
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Beads Shuttle · book & pay online</title>
  <!-- Google Font & Font Awesome for clean icons -->
  <link href="https://fonts.googleapis.com/css2?family=Inter:opsz,wght@14..32,400;14..32,500;14..32,600;14..32,700&display=swap" rel="stylesheet">
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css">
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    body {
      font-family: 'Inter', sans-serif;
      background: #f4f7fc;
      display: flex;
      justify-content: center;
      align-items: center;
      min-height: 100vh;
      padding: 1.5rem;
      color: #1e2b3c;
    }

    /* main card – clean, soft, modern */
    .booking-card {
      max-width: 750px;
      width: 100%;
      background: #ffffff;
      border-radius: 2.5rem;
      box-shadow: 0 25px 45px -12px rgba(0, 20, 30, 0.25);
      padding: 2.5rem 2rem;
      transition: all 0.2s ease;
    }

    /* header with beads shuttle logo / title */
    .header {
      display: flex;
      align-items: center;
      gap: 0.75rem;
      margin-bottom: 2.2rem;
    }

    .logo-icon {
      background: #0f5b7a;
      color: white;
      width: 48px;
      height: 48px;
      border-radius: 18px;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 1.8rem;
      box-shadow: 0 8px 16px -6px rgba(15, 91, 122, 0.3);
    }

    .logo-text h1 {
      font-size: 1.75rem;
      font-weight: 700;
      letter-spacing: -0.02em;
      line-height: 1.2;
      color: #0a2a3b;
    }

    .logo-text .tagline {
      font-size: 0.85rem;
      font-weight: 500;
      color: #5e7a8c;
      letter-spacing: 0.3px;
      margin-top: 2px;
    }

    /* progress steps (visual cue for booking flow) */
    .steps {
      display: flex;
      justify-content: space-between;
      margin-bottom: 2.3rem;
      background: #eef3f8;
      padding: 0.75rem 1.2rem;
      border-radius: 60px;
    }

    .step {
      display: flex;
      align-items: center;
      gap: 8px;
      font-size: 0.9rem;
      font-weight: 500;
      color: #6b8a9c;
    }

    .step.active {
      color: #0f5b7a;
      font-weight: 600;
    }

    .step i {
      font-size: 1.1rem;
    }

    /* main form area */
    .booking-form {
      display: flex;
      flex-direction: column;
      gap: 1.8rem;
    }

    .section-title {
      font-size: 1rem;
      font-weight: 600;
      color: #2e4b5c;
      letter-spacing: 0.2px;
      display: flex;
      align-items: center;
      gap: 8px;
      border-bottom: 2px solid #e2ebf2;
      padding-bottom: 0.75rem;
      margin-bottom: 0.5rem;
    }

    .section-title i {
      color: #0f5b7a;
      font-size: 1.1rem;
    }

    /* two-column layout for pickup / dropoff */
    .row-2col {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 1.2rem;
    }

    /* input group styling */
    .input-group {
      display: flex;
      flex-direction: column;
      gap: 6px;
    }

    .input-group label {
      font-size: 0.8rem;
      font-weight: 600;
      text-transform: uppercase;
      letter-spacing: 0.4px;
      color: #54738b;
    }

    .input-wrapper {
      display: flex;
      align-items: center;
      background: #f9fcff;
      border: 1.5px solid #d9e5ef;
      border-radius: 20px;
      padding: 0.2rem 0.2rem 0.2rem 1.2rem;
      transition: all 0.15s;
    }

    .input-wrapper:focus-within {
      border-color: #0f5b7a;
      box-shadow: 0 0 0 4px rgba(15, 91, 122, 0.1);
      background: #ffffff;
    }

    .input-wrapper i {
      color: #7b9bb0;
      font-size: 1rem;
      width: 24px;
    }

    .input-wrapper input,
    .input-wrapper select {
      width: 100%;
      padding: 0.9rem 0.8rem 0.9rem 0.4rem;
      border: none;
      background: transparent;
      font-size: 0.95rem;
      font-weight: 500;
      color: #1e2b3c;
      outline: none;
      font-family: 'Inter', sans-serif;
    }

    .input-wrapper select {
      cursor: pointer;
      appearance: none;
      background-image: url('data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="%237b9bb0" stroke-width="2"><polyline points="6 9 12 15 18 9"/></svg>');
      background-repeat: no-repeat;
      background-position: right 1rem center;
    }

    /* date & time group */
    .row-datetime {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 1.2rem;
    }

    /* car type selection — clean radio cards */
    .car-options {
      display: flex;
      gap: 1rem;
      flex-wrap: wrap;
      margin-top: 0.25rem;
    }

    .car-option {
      flex: 1 1 140px;
      display: flex;
      align-items: center;
      gap: 12px;
      background: #f9fcff;
      border: 1.5px solid #d9e5ef;
      border-radius: 30px;
      padding: 0.8rem 1.2rem;
      cursor: pointer;
      transition: all 0.15s;
      font-weight: 500;
      color: #2e4b5c;
    }

    .car-option i {
      font-size: 1.3rem;
      color: #54738b;
      width: 24px;
    }

    .car-option.selected {
      background: #e2f0f8;
      border-color: #0f5b7a;
      color: #0f5b7a;
      box-shadow: 0 4px 10px -4px rgba(15, 91, 122, 0.2);
    }

    .car-option.selected i {
      color: #0f5b7a;
    }

    /* payment section — pay before booking */
    .payment-box {
      background: #f1f9ff;
      border-radius: 24px;
      padding: 1.5rem 1.5rem 1.2rem;
      margin-top: 0.3rem;
      border: 1px solid #cde2ef;
    }

    .payment-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 1.2rem;
    }

    .payment-header span {
      font-weight: 600;
      color: #0a2a3b;
      display: flex;
      align-items: center;
      gap: 8px;
      font-size: 1rem;
    }

    .payment-header i {
      color: #0f5b7a;
    }

    .price-badge {
      background: #ffffff;
      padding: 0.45rem 1rem;
      border-radius: 50px;
      font-weight: 700;
      font-size: 1.3rem;
      color: #0f5b7a;
      box-shadow: 0 6px 12px -8px rgba(0,0,0,0.1);
      border: 1px solid #bfd8e9;
    }

    .price-badge small {
      font-size: 0.8rem;
      font-weight: 500;
      color: #54738b;
      margin-left: 4px;
    }

    /* payment method options (radio) */
    .payment-methods {
      display: flex;
      flex-wrap: wrap;
      gap: 0.8rem 1.5rem;
      margin-bottom: 1rem;
    }

    .method {
      display: flex;
      align-items: center;
      gap: 10px;
      cursor: pointer;
      font-size: 0.95rem;
      font-weight: 500;
      color: #1e2b3c;
    }

    .method input[type="radio"] {
      appearance: none;
      width: 18px;
      height: 18px;
      border: 2px solid #b2ccdd;
      border-radius: 50%;
      margin: 0;
      transition: 0.1s;
      cursor: pointer;
      display: flex;
      align-items: center;
      justify-content: center;
    }

    .method input[type="radio"]:checked {
      border-color: #0f5b7a;
      background: #0f5b7a;
      box-shadow: inset 0 0 0 4px white;
    }

    .method i {
      color: #4d6f86;
      font-size: 1.1rem;
      width: 20px;
    }

    /* card details fields – appear when card selected */
    .card-details {
      display: grid;
      grid-template-columns: 2fr 1fr 1fr;
      gap: 0.8rem;
      margin-top: 0.8rem;
      transition: all 0.2s;
    }

    .card-details .input-wrapper {
      padding-left: 0.8rem;
    }

    .card-details .input-wrapper i {
      width: 20px;
      font-size: 0.9rem;
    }

    .card-details input {
      padding: 0.7rem 0.4rem;
      font-size: 0.9rem;
    }

    /* pay now button */
    .pay-btn {
      background: #0f5b7a;
      border: none;
      border-radius: 60px;
      padding: 1.1rem 1.5rem;
      font-weight: 700;
      font-size: 1.1rem;
      color: white;
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 12px;
      cursor: pointer;
      transition: all 0.2s;
      margin-top: 0.8rem;
      box-shadow: 0 12px 22px -10px rgba(15, 91, 122, 0.5);
      letter-spacing: 0.3px;
      width: 100%;
    }

    .pay-btn i {
      font-size: 1.2rem;
    }

    .pay-btn:hover {
      background: #0a415a;
      transform: scale(0.99);
      box-shadow: 0 12px 20px -8px rgba(15, 91, 122, 0.7);
    }

    .pay-btn:active {
      background: #083649;
    }

    /* fine print & disabled simulation */
    .secure-note {
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 8px;
      font-size: 0.75rem;
      color: #6f8da0;
      margin-top: 0.6rem;
    }

    .secure-note i {
      font-size: 0.8rem;
    }

    /* message / toast (for interaction) */
    .toast-message {
      background: #1e3b4b;
      color: white;
      padding: 0.8rem 1.5rem;
      border-radius: 60px;
      font-size: 0.9rem;
      font-weight: 500;
      display: inline-block;
      box-shadow: 0 8px 18px -8px rgba(0,0,0,0.2);
      animation: fadeSlide 0.25s ease;
    }

    @keyframes fadeSlide {
      0% { opacity: 0; transform: translateY(8px); }
      100% { opacity: 1; transform: translateY(0); }
    }

    .hidden {
      display: none !important;
    }

    /* responsive adjustments */
    @media (max-width: 580px) {
      body {
        padding: 1rem;
      }

      .booking-card {
        padding: 1.8rem 1.2rem;
        border-radius: 2rem;
      }

      .header {
        margin-bottom: 1.5rem;
      }

      .logo-icon {
        width: 42px;
        height: 42px;
        font-size: 1.5rem;
      }

      .logo-text h1 {
        font-size: 1.5rem;
      }

      .steps {
        padding: 0.5rem 0.8rem;
      }

      .step span {
        font-size: 0.75rem;
      }

      .step i {
        font-size: 0.9rem;
      }

      .row-2col, .row-datetime {
        grid-template-columns: 1fr;
        gap: 1rem;
      }

      .car-options {
        flex-direction: column;
      }

      .car-option {
        padding: 0.7rem 1rem;
      }

      .card-details {
        grid-template-columns: 1fr;
        gap: 0.8rem;
      }

      .payment-box {
        padding: 1.2rem 1rem;
      }

      .price-badge {
        font-size: 1.1rem;
        padding: 0.35rem 0.8rem;
      }
    }

    @media (max-width: 400px) {
      .steps {
        flex-wrap: wrap;
        gap: 6px;
        justify-content: center;
        border-radius: 30px;
      }

      .step {
        font-size: 0.7rem;
      }

      .method {
        font-size: 0.85rem;
      }

      .pay-btn {
        font-size: 1rem;
        padding: 1rem;
      }
    }

    /* small polish for active step 2 */
    .step:nth-child(2) {
      color: #0f5b7a;
      font-weight: 600;
    }
  </style>
</head>
<body>
  <div class="booking-card">
    <!-- header -->
    <div class="header">
      <div class="logo-icon">
        <i class="fas fa-bus"></i>
      </div>
      <div class="logo-text">
        <h1>Beads Shuttle</h1>
        <div class="tagline">pay first, then ride</div>
      </div>
    </div>

    <!-- steps (booking → pay → ticket) -->
    <div class="steps">
      <div class="step active">
        <i class="fas fa-route"></i> <span>1. Ride</span>
      </div>
      <div class="step active">
        <i class="fas fa-credit-card"></i> <span>2. Pay</span>
      </div>
      <div class="step">
        <i class="fas fa-ticket-alt"></i> <span>3. Ticket</span>
      </div>
    </div>

    <!-- form -->
    <form class="booking-form" id="bookingForm">
      <!-- pickup & dropoff -->
      <div class="section-title">
        <i class="fas fa-map-pin"></i> Trip details
      </div>
      <div class="row-2col">
        <div class="input-group">
          <label>From</label>
          <div class="input-wrapper">
            <i class="fas fa-circle-dot"></i>
            <input type="text" id="from" placeholder="Pickup location" value="Downtown Hub" required>
          </div>
        </div>
        <div class="input-group">
          <label>To</label>
          <div class="input-wrapper">
            <i class="fas fa-flag-checkered"></i>
            <input type="text" id="to" placeholder="Destination" value="Airport Terminal" required>
          </div>
        </div>
      </div>

      <!-- date & time -->
      <div class="row-datetime">
        <div class="input-group">
          <label>Date</label>
          <div class="input-wrapper">
            <i class="fas fa-calendar-alt"></i>
            <input type="date" id="date" value="2025-06-15" required>
          </div>
        </div>
        <div class="input-group">
          <label>Time</label>
          <div class="input-wrapper">
            <i class="fas fa-clock"></i>
            <input type="time" id="time" value="09:30" required>
          </div>
        </div>
      </div>

      <!-- car type options -->
      <div class="section-title">
        <i class="fas fa-car-side"></i> Choose your ride
      </div>
      <div class="car-options" id="carOptions">
        <div class="car-option selected" data-car="sedan" data-price="45">
          <i class="fas fa-car"></i> Sedan · $45
        </div>
        <div class="car-option" data-car="suv" data-price="65">
          <i class="fas fa-truck"></i> SUV · $65
        </div>
        <div class="car-option" data-car="van" data-price="80">
          <i class="fas fa-van-shuttle"></i> Van · $80
        </div>
      </div>

      <!-- payment section (pay before booking) -->
      <div class="payment-box">
        <div class="payment-header">
          <span><i class="fas fa-lock"></i> Pay before booking</span>
          <div class="price-badge" id="totalPrice">$45<small>USD</small></div>
        </div>

        <!-- payment methods -->
        <div class="payment-methods" id="paymentMethods">
          <label class="method">
            <input type="radio" name="payment" value="card" checked> <i class="fas fa-credit-card"></i> Credit card
          </label>
          <label class="method">
            <input type="radio" name="payment" value="apple"> <i class="fab fa-apple"></i> Apple Pay
          </label>
          <label class="method">
            <input type="radio" name="payment" value="google"> <i class="fab fa-google-pay"></i> Google Pay
          </label>
        </div>

        <!-- card fields (visible by default) -->
        <div class="card-details" id="cardDetails">
          <div class="input-wrapper">
            <i class="fas fa-credit-card"></i>
            <input type="text" id="cardNumber" placeholder="Card number" value="4242 4242 4242 4242">
          </div>
          <div class="input-wrapper">
            <i class="fas fa-calendar"></i>
            <input type="text" id="expiry" placeholder="MM/YY" value="12/28">
          </div>
          <div class="input-wrapper">
            <i class="fas fa-lock"></i>
            <input type="text" id="cvc" placeholder="CVC" value="123">
          </div>
        </div>

        <!-- pay & book button -->
        <button type="submit" class="pay-btn" id="payButton">
          <i class="fas fa-shield-alt"></i> Pay & confirm booking
        </button>
        <div class="secure-note">
          <i class="fas fa-lock"></i> Secure payment · You'll receive ticket after payment
        </div>
      </div>
    </form>

    <!-- hidden toast message container -->
    <div id="toastContainer" style="margin-top: 1.2rem; text-align: center;"></div>
  </div>

  <script>
    (function() {
      // DOM elements
      const carOptions = document.querySelectorAll('.car-option');
      const totalPriceEl = document.getElementById('totalPrice');
      const paymentRadios = document.querySelectorAll('input[name="payment"]');
      const cardDetails = document.getElementById('cardDetails');
      const bookingForm = document.getElementById('bookingForm');
      const toastContainer = document.getElementById('toastContainer');

      // Price per car
      const carPrices = {
        sedan: 45,
        suv: 65,
        van: 80
      };

      // --- Car selection & price update ---
      function updatePriceFromSelectedCar() {
        const selectedCar = document.querySelector('.car-option.selected');
        if (selectedCar) {
          const carType = selectedCar.dataset.car;
          const price = carPrices[carType] || 45;
          totalPriceEl.innerHTML = `$${price}<small>USD</small>`;
        }
      }

      // handle car option click
      carOptions.forEach(option => {
        option.addEventListener('click', function(e) {
          // remove selected class from all
          carOptions.forEach(opt => opt.classList.remove('selected'));
          this.classList.add('selected');
          updatePriceFromSelectedCar();
        });
      });

      // initial price update
      updatePriceFromSelectedCar();

      // --- Payment method toggle (card details visibility) ---
      function toggleCardDetails() {
        const selectedMethod = document.querySelector('input[name="payment"]:checked').value;
        if (selectedMethod === 'card') {
          cardDetails.classList.remove('hidden');
        } else {
          cardDetails.classList.add('hidden');
        }
      }

      // add event listeners to payment radios
      paymentRadios.forEach(radio => {
        radio.addEventListener('change', toggleCardDetails);
      });

      // initial check
      toggleCardDetails();

      // --- Form submission (pay before booking simulation) ---
      bookingForm.addEventListener('submit', function(e) {
        e.preventDefault();

        // validate minimal fields (simple front-end check)
        const from = document.getElementById('from').value.trim();
        const to = document.getElementById('to').value.trim();
        const date = document.getElementById('date').value;
        const time = document.getElementById('time').value;

        if (!from || !to || !date || !time) {
          showToast('❌ Please fill in all trip details.', '#b33a3a');
          return;
        }

        // check if payment method is card, then validate card fields (basic)
        const selectedPayment = document.querySelector('input[name="payment"]:checked').value;
        if (selectedPayment === 'card') {
          const cardNumber = document.getElementById('cardNumber').value.trim();
          const expiry = document.getElementById('expiry').value.trim();
          const cvc = document.getElementById('cvc').value.trim();

          if (!cardNumber || !expiry || !cvc) {
            showToast('⚠️ Please enter card details to proceed.', '#b85b1a');
            return;
          }
          // simple simulated validation: card number length
          if (cardNumber.replace(/\s/g, '').length < 12) {
            showToast('💳 Please enter a valid card number.', '#b85b1a');
            return;
          }
        }

        // If everything ok → simulate payment success and booking confirmation
        // (pay before applying for ticket – we confirm payment, then show "ticket issued")

        // Show "processing" then success message
        const payBtn = document.getElementById('payButton');
        const originalText = payBtn.innerHTML;
        payBtn.innerHTML = '<i class="fas fa-spinner fa-pulse"></i> Processing payment...';
        payBtn.disabled = true;

        setTimeout(() => {
          // reset button
          payBtn.innerHTML = originalText;
          payBtn.disabled = false;

          // build ticket summary
          const selectedCar = document.querySelector('.car-option.selected');
          const carName = selectedCar ? selectedCar.innerText.split('·')[0].trim() : 'Sedan';
          const priceText = totalPriceEl.innerText.split('USD')[0].trim();

          // Show success message (toast)
          showToast(`✅ Payment successful! Your ${carName} is booked. Ticket will be sent.`, '#0f5b7a', 4000);

          // Optionally, show extra info as second toast or clear
          setTimeout(() => {
            if (toastContainer.firstChild) {
              // fade out after 4 sec automatically (only if still exists)
            }
          }, 4000);

        }, 1200); // simulate network delay
      });

      // Helper: show toast message with custom bg
      function showToast(message, bgColor = '#1e3b4b', duration = 3000) {
        // clear any existing toast
        toastContainer.innerHTML = '';
        const toast = document.createElement('div');
        toast.className = 'toast-message';
        toast.style.backgroundColor = bgColor;
        toast.style.color = 'white';
        toast.style.padding = '0.8rem 1.8rem';
        toast.style.borderRadius = '60px';
        toast.style.fontWeight = '500';
        toast.style.boxShadow = '0 10px 20px -8px rgba(0,0,0,0.2)';
        toast.textContent = message;
        toastContainer.appendChild(toast);

        // auto remove after duration
        if (duration > 0) {
          setTimeout(() => {
            if (toast.parentNode === toastContainer) {
              toast.style.opacity = '0';
              toast.style.transition = 'opacity 0.3s';
              setTimeout(() => {
                if (toast.parentNode === toastContainer) {
                  toastContainer.removeChild(toast);
                }
              }, 300);
            }
          }, duration);
        }
      }

      // additional polish: when user clicks Apple Pay / Google Pay, we hide card fields and also show a little toast? no need.
      // Make sure initial card details visible if card selected
      // already handled.

      // If user changes payment to apple/google, card fields hide. Also if they click pay, we skip card validation (we already check selectedPayment)
      // everything fine.

      // reset card details visibility if user reloads manually? no.

      // extra: car selection can be clicked, we already did.
    })();
  </script>
</body>
</html>
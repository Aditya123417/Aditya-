          </div>
          <div style="display:flex;flex-direction:column;gap:6px;align-items:flex-end">
            <div class="qty" aria-label="quantity">
              <button class="dec" data-id="${ci.id}">−</button>
              <div style="min-width:20px;text-align:center">${ci.qty}</div>
              <button class="inc" data-id="${ci.id}">+</button>
            </div>
            <button class="remove" data-id="${ci.id}">Remove</button>
          </div>
        `;
        list.appendChild(li);
        subtotal += p.price * ci.qty;
      });

      document.getElementById('subtotal').textContent = subtotal;
      // attach handlers
      document.querySelectorAll('.inc').forEach(b=> b.addEventListener('click', ()=> changeQty(b.dataset.id, 1)));
      document.querySelectorAll('.dec').forEach(b=> b.addEventListener('click', ()=> changeQty(b.dataset.id, -1)));
      document.querySelectorAll('.remove').forEach(b=> b.addEventListener('click', ()=> removeItem(b.dataset.id)));
    }

    // Checkout flow
    function checkout(){
      if(cart.length === 0){
        alert('Cart is empty. Koi item add karein.');
        return;
      }
      const address = document.getElementById('address').value.trim();
      const items = cart.map(ci=>{
        const p = findProduct(ci.id);
        return `${p.name} x ${ci.qty} = ₹ ${p.price * ci.qty}`;
      }).join('\n');
      const subtotal = document.getElementById('subtotal').textContent;
      const summary = `Order Summary:\n\n${items}\n\nSubtotal: ₹ ${subtotal}\n\nDelivery Address:\n${address || '(Not provided)'}\n\nThank you! Your order is placed.`;
      // In real app we'd send this to server. For now show and clear.
      alert(summary);
      clearCart();
      document.getElementById('address').value = '';
    }

    // Setup buttons
    document.getElementById('checkout-btn').addEventListener('click', checkout);
    document.getElementById('clear-btn').addEventListener('click', ()=> {
      if(confirm('Clear the entire cart?')) clearCart();
    });

    // Init app
    loadCart();
    renderProducts();
    renderCart();
  </script>
</body>
</html>

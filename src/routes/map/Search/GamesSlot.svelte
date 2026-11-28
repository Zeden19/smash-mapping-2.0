<script>
  let {option, height = `12px`} = $props();

  let hidden = $state(false)

</script>

<span>
  <img src={option.src} {height} alt={option.label} {hidden} onerror={() => (hidden = true)} />
  {option.label}
</span>

<style>
  span {
    display: flex;
    align-items: center;
    gap: 2px;
  }
</style>